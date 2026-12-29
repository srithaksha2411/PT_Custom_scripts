# PT-ORCA penetration testing framework

PT-ORCA runs the scanning part of an authorised penetration test in fixed, documented steps, and keeps evidence for every result.
This guide is for penetration testers and team leads.

**Test only systems you have written authorisation for.** The tool checks scope, dates and permissions, but it cannot know whether the client really agreed.

All examples use reserved names and addresses (`example.com`, `203.0.113.0/24`, `192.0.2.0/24`). Replace them only with targets your client approved.

## Contents
1. [Purpose](#1-purpose)
2. [Architecture and workflow](#2-architecture-and-workflow)
3. [System requirements](#3-system-requirements)
4. [Installation and services](#4-installation-and-services)
5. [Initial setup](#5-initial-setup)
6. [Configuration: pt-orc.conf](#6-configuration-pt-orcconf)
7. [Using /pentest](#7-using-pentest)
8. [Create and resume an engagement](#8-create-and-resume-an-engagement)
9. [Scripts and test types](#9-scripts-and-test-types)
10. [Command-line options](#10-command-line-options)
11. [Sample commands](#11-sample-commands)
12. [Tool inventory](#12-tool-inventory)
13. [PostgreSQL and Metasploit](#13-postgresql-and-metasploit)
14. [Internal subnet workflow](#14-internal-subnet-workflow)
15. [Evidence and report folders](#15-evidence-and-report-folders)
16. [combined_review.txt and scripts_used.txt](#16-combined_reviewtxt-and-scripts_usedtxt)
17. [Troubleshooting](#17-troubleshooting)
18. [Authorisation, limitations and validation status](#18-authorisation-limitations-and-validation-status)

## 1. Purpose
- Repeatable external and internal network assessments: DNS, IP ownership, host discovery, ports and services, TLS, web, WordPress and service checks.
- Nothing is sent to a target that is not in scope, not permitted, or outside the testing window.
- Reports show what was tested, what was not, and why. A check without a finding is never called "secure".

It does not exploit systems, try password lists, or write the final client report. An analyst must verify the findings.

## 2. Architecture and workflow
```
pt-orc.conf --(00 --init)--> scope file, testing window, permissions     checked before anything is sent
                                    |
     01 DNS -> 02 IP analysis -> 03 port and service scan -> 04 TLS
                                    |-> 05 web -> 06 WordPress
                                    |-> 07 service verification
                                    |
                 evidence/  (the record, never edited)
                                    |
                 results/   (readable reports, rebuilt from evidence)
```

| Part | Role |
|---|---|
| `scripts/00_*.sh` to `07_*.sh` | The commands you run |
| `scripts/orc-*.sh` | Shared shell code: scope gate, evidence folders, database |
| `scripts/orc_*.py`, `scripts/python/` | Rules, reports and project tool. The files in `scripts/` only start the modules in `scripts/python/` |
| `scripts/rules/` | Rules for guided mode and the list of stages |
| `.claude/skills/pentest/` | The `/pentest` assistant for Claude Code |
| `tests/`, `docs/` | Offline tests; detailed documentation |

### Operational stages and legacy stages
| Stages | Status |
|---|---|
| 00 to 07 | **Integrated.** Use these |
| 08 App and API, 09 AI/LLM, 10 Cloud, 11 Active Directory, 12 Report pack, 13 Active fuzzing, 14 Vulnerability corpus, 15 Attack path | **Not implemented and not validated.** Do this work by hand, or report it as NOT TESTED |

Stages 08 to 15 were scripts of an earlier project. Their code is not part of the source package. Old copies placed in `scripts/reference/` are blocked by the
`pt-orc.conf` in that folder; do not remove it. Reasons: [docs/legacy_stages.md](docs/legacy_stages.md).

### External workflow
1. 01 finds domains, host names and addresses.
2. 02 shows who owns each address. Addresses that are not authorised get passive lookups only.
3. **The client confirms which addresses are theirs.** Add them to `TARGET_IPS`, then run `--init` and `--check` again.
4. 03, then 04.
5. 05 by hand, after a finished run of 03 in the same testing window.
6. 06 by hand, only if 05 recognised WordPress.
7. 07 by hand, after 03.

A host name is tested only if every address it resolves to is authorised. Discovery never adds anything to the scope.

The internal workflow is in [section 14](#14-internal-subnet-workflow).

## 3. System requirements
| Item | Requirement |
|---|---|
| Operating system | Kali Linux (rolling). Developed and tested there; other systems are not tested. Windows and macOS are not supported |
| Shell and Python | Bash; Python 3.11 or newer (tested with 3.13). Only the standard library is used, no `pip install` |
| Rights | `sudo` for scans. Setup, planning and proposals work without |
| Services | PostgreSQL and the Metasploit database, for Script 03 |
| Network | External: internet access from the address the client allowed. Internal: access to the client network; ARP discovery needs a bridged network card, not NAT |
| Optional | Claude Code, only for `/pentest` |

In a virtual machine behind NAT keep `TCP_SCAN_TYPE="connect"` (the default). Raw packet scans do not work reliably there.

## 4. Installation and services
Mandatory tools:
```bash
sudo apt update
sudo apt install -y python3 curl jq whois bind9-dnsutils iproute2 openssl git \
    nmap masscan metasploit-framework postgresql
```
Recommended tools. Without one of them its check is skipped and the report says so:
```bash
sudo apt install -y traceroute netdiscover naabu subfinder amass dnsx httpx-toolkit theharvester gobuster dnsmap \
    testssl.sh ffuf whatweb wafw00f nikto dirb wpscan enum4linux-ng mosquitto-clients \
    redis-tools default-mysql-client postgresql-client snmp ldap-utils
```
Two optional tools have no Kali package:
- `puredns` (Script 01): see https://github.com/d3mondev/puredns. It also needs `massdns` (`sudo apt install massdns`).
- `mongosh` (Script 03): see https://www.mongodb.com/docs/mongodb-shell/install/.

Services and databases:
```bash
sudo systemctl start postgresql          # after every restart of the computer, or once: sudo systemctl enable postgresql
sudo msfdb init                          # once: creates the Metasploit database
sudo msfconsole -q -x "db_status; exit"  # must say "Connected to msf"
sudo wpscan --update                     # once, for Script 06; repeat about every month
```
No script installs a tool or starts a service.

## 5. Initial setup
```bash
git clone <repository URL> Pentest
cd Pentest
chmod +x scripts/0*.sh                   # needed if the files came from a ZIP or a web upload
sha256sum -c --quiet MANIFEST.sha256     # no output = all files are complete
cd scripts
nano pt-orc.conf                         # fill in SECTION 1
./00_pt-orc.sh --init                    # writes config/scope_authorised.json
./00_pt-orc.sh --check                   # shows targets, dates and permissions
```
- Run all script commands from the `scripts/` folder.
- Repeat `--init` and `--check` after every change of `pt-orc.conf`.
- Never edit `config/scope_authorised.json` by hand.
- The manifest check reports `pt-orc.conf` as changed once you filled it in. That is expected.
- `pt-orc.conf` is tracked in Git as an empty template. **Never commit it with client data or keys.**

`/pentest` can do this setup for you, in a separate folder per project ([section 8](#8-create-and-resume-an-engagement)). This is the better way for client work.

## 6. Configuration: pt-orc.conf
For each engagement you edit section 1. Permissions and tuning have working defaults.

### Section 1: client
| Setting | Meaning | Example |
|---|---|---|
| `PROJECT_NAME` | Unique name of the engagement; also the evidence folder | `Demo-PTE-Jan2027` |
| `ENGAGEMENT_PROFILE` | Test type, see below | `external` |
| `MODE` | `auto` takes it from the test type; `pte` external, `pti` internal | `auto` |
| `TESTING_DEPTH` | Recorded only; changes nothing | `standard` |
| `GLOBAL_TIER` | Speed: `ghost`, `normal`, `loud`, `evasion` | `normal` |
| `AUTHORISATION_REF`, `APPROVED_BY` | Signed agreement and approver | `SOW-2027-014` |
| `RULES_OF_ENGAGEMENT` | Text for the record | |
| `WINDOW_START`, `WINDOW_END` | Testing window, `YYYY-MM-DD`, whole days. Empty: today and the next 14 days | `2027-01-05` |
| `TARGET_DOMAINS` | Domains without `https://` | `example.com` |
| `INCLUDE_SUBDOMAINS` | `1`: all subdomains are in scope; `0`: only listed names | `1` |
| `TARGET_HOSTNAMES` | More host names in scope | `portal.example.net` |
| `TARGET_IPS` | Addresses in scope | `203.0.113.10` |
| `TARGET_SUBNETS` | Ranges in scope | `192.0.2.0/24` |
| `EXCLUDE_TARGETS` | Never touch these | `192.0.2.5` |
| `PRIVATE_IP_OVERRIDES` | Private addresses allowed in an external test | |
| `TESTER_IP` | Your public address. 01 and 03 stop if the real one differs | `198.51.100.7` |
| `TESTER_EXCLUDE_IPS` | Other tester computers to leave out | |

### Test types
| `ENGAGEMENT_PROFILE` | Mode | Steps that Script 00 runs |
|---|---|---|
| `external`, `web` | pte | 1 2 3 4 |
| `api`, `cloud` | pte | 1 2 4 |
| `ai_llm`, `retest` | pte | 4 |
| `internal` | pti | 1 2 3 4 (do not use 00 for it, see section 14) |
| `ad` | pti | 1 2 3 |
| `hybrid` | set `MODE` yourself | 1 2 3 4; run the external and the internal side separately |

The names `ai_llm`, `cloud` and `ad` choose steps only. There is no AI, cloud or Active Directory testing.

### Section 3: permissions
Each flag is `auto` (default of the test type), `1` (on) or `0` (off). `--yes` never overrides a flag.

| Flag `ENG_ALLOW_...` | Allows | Used by |
|---|---|---|
| `THIRD_PARTY_OSINT` | Sending names and addresses to outside services (crt.sh, Shodan, VirusTotal, WPScan) | 01, 02, 06 |
| `ACTIVE_DNS` | Zone transfer, DNS brute force | 01 |
| `PORT_SCAN` | Host discovery, port scans | 02, 03 |
| `SERVICE_ENUM` | Reading service checks | 01, 03, 04, 07 |
| `WEB_DISCOVERY` | Web requests | 05, 06 |
| `INJECTION_PROBES` | One harmless attack string and wafw00f | 05 |
| `CREDENTIAL_TESTS` | Anonymous access, default logins, user names. **Can lock accounts** | 03, 05, 06, 07 |
| `STATE_CHANGING` | GraphQL POST; with `CREDENTIAL_TESTS` also the lockout check | 05 |
| `DOS_RISK` | Nmap scripts that can disturb a service | 03 |

`CREDENTIAL_TESTS`, `STATE_CHANGING` and `DOS_RISK` are never on by default. Set them to `1` only with the client's approval. The other flags in the file only
decide what guided mode lists as work by hand.

### Section 4: tuning, the settings you may need
| Setting | Default | Meaning |
|---|---|---|
| API keys (`SHODAN_API_KEY`, `VIRUSTOTAL_API_KEY`, `ABUSEIPDB_API_KEY`, `SECURITYTRAILS_API_KEY`, `CENSYS_*`) | empty | Empty: that source is skipped |
| `GLOBAL_PROXY_URL` | empty | Proxy for tools such as curl; never for nmap or masscan |
| `ENABLE_AMASS`, `AMASS_BRUTE` | 0, 0 | Use amass in 01 |
| `TCP_SCAN_TYPE` | `connect` | `syn` needs a direct network connection |
| `FAST_TCP_SCANNER` | `masscan` | Or `naabu`, `db_nmap`. Not used with `connect` |
| `SUBNET_TIER_MAP` | empty | Speed per range, for example `("192.0.2.0/28:ghost")` |
| `BATCH_SIZE` | 5 | Internal: hosts per batch, 5 or 10 |
| `MAX_SUBNET_PREFIX` | 22 | Internal: largest range for discovery |
| `DISCOVERY_MAX_RATE` | 100 | Internal: packets per second in discovery |
| `TESTSSL_TIMEOUT` | 600 | Seconds per endpoint in 04 |
| `WEB_MAX_REQUESTS` | 6500 | Requests per endpoint in 05. `0` = no limit, only with the client's approval |
| `WPSCAN_TIMEOUT`, `WPSCAN_API_TOKEN` | 1800, empty | 06; the token is needed for known vulnerabilities |
| `VERIFY_TIMEOUT` | 60 | Seconds per check in 07 |

## 7. Using /pentest
`/pentest` is an assistant inside Claude Code. It creates projects, shows the next command, checks the saved records and helps to review reports.
**It never starts a scan.** You run every command yourself in a second terminal.

1. Install Claude Code (https://code.claude.com/docs) and check it: `claude --version`.
2. Start it in the main folder of the repository, not in `scripts/`:
   ```bash
   cd Pentest
   claude
   ```
3. Type `/pentest`.

| First menu | Effect |
|---|---|
| Create new project | Name, profile, label, notes, checklist; saved after you confirm |
| Resume existing project | Dashboard: what ran, what is missing, next step |
| View project progress | Dates and progress only |
| Review reports and decisions | Read reports; record a review decision; see earlier decisions |
| Exit | Type it at any question |

| Project menu | Effect |
|---|---|
| Next stage | Sets up the project once, then shows one command at a time |
| Review a stage | Ten checks of one stage, and exactly what is missing |
| Checklist, reports and findings | Checklist of all 15 stages, check of saved files, rebuild of reports, findings and their status |
| Reviews, history and summaries | Decisions, history, executive or daily summary |

- What `/pentest` shows is processed by the AI service. Check whether your client allows this.
- Without Claude Code: `python3 -I -B scripts/orc_projects.py` in the main folder offers create, resume, progress and review decisions in a terminal.
- Do not type passwords or keys into notes or remarks.
- A review decision is a note. It never permits a scan.

## 8. Create and resume an engagement
**Create**
1. `/pentest`, *Create new project*. Answer the questions and choose *Save*.
2. *Next stage*: enter the targets, authorisation, approver and testing window. Confirm only if the client approved exactly these.
3. The project now has its own copy of the scripts and its own configuration in `engagements/<project>/scripts/`.
4. Copy the command that is shown and run it in another terminal. The first ones are `--init` and `--check`.
5. When it has ended, say **Completed**. The assistant checks the records, updates the reports and shows the next command.

**Resume**
1. `/pentest`, *Resume existing project*, choose the name. The dashboard shows what is done and what is missing.
2. *Next stage* continues where the records end. An interrupted internal discovery continues with `--resume`; an interrupted batch with the same batch file.

**Without /pentest**: use the setup in [section 5](#5-initial-setup). Evidence is then in `scripts/evidence/<project>/`. To resume, keep the same `PROJECT_NAME` and continue with the
next step.

Existing projects do not get newer scripts automatically. The dashboard shows the difference.

## 9. Scripts and test types
| Script | Purpose | External | Internal | Started by 00 |
|---|---|---|---|---|
| `00_pt-orc.sh` | Setup, check, and running steps 1 to 4 | yes | `--init` and `--check` only | - |
| `01_dns_recon.sh` | Domains, host names, DNS records, email security, addresses | yes | if there are domains | yes |
| `02_ip_analysis.sh` | Ownership and reputation of addresses | yes | if needed | yes |
| `02_ip_analysis.sh --discover` | Host discovery and classification | no | yes | no |
| `03_comp_scan.sh` | Ports, services, enumeration | yes | one approved batch per command | yes |
| `04_tls_scan.sh` | Certificates, protocols, ciphers | yes | approved list | yes |
| `05_web_enum.sh` | Web servers: headers, technologies, exposed content | yes | approved list | no |
| `06_wpscan.sh` | WordPress sites that 05 recognised | yes | approved list | no |
| `07_service_verify.sh` | Encryption, signing and access without a login | yes | approved list | no |

05 and 07 take their targets from the saved results of 03, and 06 from those of 05. You can choose from these targets, but not add to them.

Which stages belong to a test type is shown by `/pentest`. 05: all types except `ad`. 06: `external`, `internal`, `web`, `hybrid`. 07: all types except `ai_llm`.

## 10. Command-line options
Every script also refuses unknown options. `--help` exists in Scripts 00 and 02 only; the others have their options at the top of the file. No assessment script has a `--mode`
option.

Two options work in all of 01 to 07:

| Option | Effect |
|---|---|
| `--dry-run` | Shows the plan, sends nothing to a target |
| `--yes` | Skips the question before the start. Scope, window and permissions are still checked |

### 00_pt-orc.sh
| Option | Effect |
|---|---|
| `--init` | Checks section 1 of `pt-orc.conf` and writes the scope file. No root needed |
| `--check` | Shows targets, steps and permissions; compares scope file and configuration. No root needed |
| `--profile <type>` | Another test type for this run |
| `--list-profiles` | Lists the test types and their steps |
| `--from <N>`, `--only <N>`, `--skip <N>` | Start at, run only, or leave out a step (1 to 4). `--skip` can be repeated |
| `--mode <pti\|pte>` | Other mode for this run |
| `--tier <name>` | `ghost`, `normal`, `loud` or `evasion` |
| `--guided` | External only: shows recommended actions; each one needs the typed word APPROVE |
| `--continue-on-error` | Goes on after a failed step |
| `--dry-run`, `--yes`, `-h`, `--help` | As above; help |
| `--skip-active` | Passed to 01 |
| `--phase`, `--continue`, `--masscan-only`, `--reuse-workspace` | Passed to 03 |
| `--fast` | Passed to 04 |

### 01_dns_recon.sh (root)
| Option | Effect |
|---|---|
| `--skip-active` | No zone transfer and no brute force |
| `--append` | Adds to the list of targets instead of replacing it |

### 02_ip_analysis.sh (root only for ARP discovery)
| Option | Effect |
|---|---|
| no option | Ownership and reputation of the addresses from 01 and `TARGET_IPS` |
| `--targets "<ip> <ip>"` | Only these addresses |
| `--discover` | Internal: host discovery |
| `--range <CIDR>` | With `--discover`: this range |
| `--resume` | With `--discover`: finish an interrupted run, Nmap only |
| `--offline` | With `--discover`: classify saved records, send nothing |
| `--records <nmap.xml>` | With `--discover`: also use this saved record. Can be repeated |
| `--down-evidence <csv>` | With `--discover`: approved evidence that hosts are down |
| `--check-approved <file>` | Checks a signed list of UP hosts. Sends nothing |
| `--check-approved-unknown <file>` | The same for UNKNOWN hosts |
| `-h`, `--help` | Help |

### 03_comp_scan.sh (root, except the first three)
| Option | Effect |
|---|---|
| `--plan --hosts <file> [--unknown-hosts <file>]` | Internal: splits signed hosts into batches. Sends nothing |
| `--status` | Internal: progress of the batches. Sends nothing |
| `--tls-candidates` | Internal: proposes TLS endpoints for 04. Sends nothing |
| `--targets-file <batch file>` | Internal: scans one planned batch |
| `--phase <name>` | `discovery`, `tcp`, `udp`, `enum`, `report` or `all` (default) |
| `--continue` | After `--phase`, also run the later phases |
| `--tier <name>` | Speed. Refused for an internal batch |
| `--reuse-workspace` | Keeps the Metasploit workspace. Refused if it holds other data |
| `--masscan-only` | Only the first fast TCP pass |
| `--decoys` | Adds decoy addresses. Needs written approval and `TCP_SCAN_TYPE="syn"` |
| `--idle-scan <ip>` | Scan through a third host. Needs written approval and `TCP_SCAN_TYPE="syn"` |

### 04_tls_scan.sh (root)
| Option | Effect |
|---|---|
| `--targets <file>` | List of `ip:port`. Internal: the signed list, the only accepted input |
| `--host <ip:port>` | One endpoint. Can be repeated |
| `--host-only` | Use only the `--host` values |
| `--fast` | Without testssl: certificate and cipher check only |
| `--grab-screens`, `--output-dir <folder>` | Screenshots. **Not usable:** needs a helper file that is not included |

### 05_web_enum.sh (use sudo)
| Option | Effect |
|---|---|
| `--web-candidates` | Internal: proposes web endpoints. Sends nothing |
| `--targets <file>` | Internal: the signed list, mandatory. External: choose from the evidence |
| `--host <value>` | External: only this address, `ip:port`, name or URL. Can be repeated |
| `--profile <name>` | `quick` (T01 to T04), `standard` (default, without T06, T10, T11), `deep` (all 18) |
| `--only-test <N>`, `--skip-test <N>` | Choose tests by number. Can be repeated |
| `--tier <name>` | Speed |
| `--max-requests <N>` | Limit per endpoint; `0` = none, only with the client's approval |
| `--wordlist <file>`, `--ext <list>` | Word list and file extensions of T05. Extensions are used in `deep` only |
| `--intercept-proxy <url>` | Sends the curl requests through Burp or ZAP |

Tests: 1 headers and technologies, 2 security headers, 3 CORS, 4 WAF detection, 5 directories and files, 6 Nikto, 7 JavaScript, 8 API endpoints, 9 sensitive files,
10 virtual hosts, 11 403 bypass, 12 cookies, 13 open redirect, 14 login pages, 15 CMS, 16 GraphQL, 17 OAuth and OIDC, 18 client-side security.
With a request limit, wafw00f and Nikto are not used, so the report shows T04 as partial and T06 as skipped.

### 06_wpscan.sh (use sudo)
| Option | Effect |
|---|---|
| `--wp-candidates` | Internal: proposes WordPress sites. Sends nothing |
| `--targets <file>` | Internal: the signed list, mandatory. External: choose from the evidence |
| `--host <value>` | External: only this address, `ip:port` or name. Can be repeated |
| `--deep` | Also tries folders of popular plugins and themes: some thousand requests per site. Needs `WEB_MAX_REQUESTS=0` |

### 07_service_verify.sh (use sudo)
| Option | Effect |
|---|---|
| `--service-candidates` | Internal: proposes services. Sends nothing |
| `--targets <file>` | Internal: the signed list, mandatory. External: choose from the evidence |
| `--host <ip or ip:port>` | External: only this address. Can be repeated |
| `--only-check <name>`, `--skip-check <name>` | Choose checks. Can be repeated |
| `--list-checks` | Lists the checks and their permission. `PROJECT_NAME` must be set |

Checks with `SERVICE_ENUM`: `ssh` `smb` `rdp` `nfs` `smtp` `pop3` `imap` `vnc` `memcached` `redis` `docker` `elasticsearch` `etcd` `vault`.
Checks that also need `CREDENTIAL_TESTS=1`: `consul` `kubernetes` `ftp_anonymous` `mysql_empty` `postgres_empty` `ldap_anonymous` `snmp_public` `ipmi_cipher0`.

### Rebuild reports
```bash
python3 -I -B orc_results.py --project <project>      # in scripts/; offline, from the saved evidence
```

### Exit codes of 01 to 07
| Code | Meaning |
|---|---|
| 0 | The script reached its end. Read the report: parts can still be incomplete |
| 1 | Refused by a check, a mandatory tool is missing, or failed |
| 3 | Declined at the question, or the activity is not permitted |

## 11. Sample commands
Run them in `scripts/` of the repository or of the project, after `--init` and `--check` passed. Do the dry run first.

**External** (`TARGET_DOMAINS="example.com"`)
```bash
sudo ./01_dns_recon.sh --dry-run
sudo ./01_dns_recon.sh
sudo ./02_ip_analysis.sh
#  now the client confirms its addresses: TARGET_IPS="203.0.113.10 203.0.113.11"
./00_pt-orc.sh --init && ./00_pt-orc.sh --check
sudo ./03_comp_scan.sh --dry-run
sudo ./03_comp_scan.sh
sudo ./04_tls_scan.sh
sudo ./05_web_enum.sh --dry-run
sudo ./05_web_enum.sh
sudo ./05_web_enum.sh --host 203.0.113.10:443 --profile quick      # only one endpoint
sudo ./06_wpscan.sh --dry-run                                      # only if 05 recognised WordPress
sudo ./06_wpscan.sh
sudo ./07_service_verify.sh --dry-run
sudo ./07_service_verify.sh
```
Steps 1 to 4 can also be started together, for example after the client confirmed the addresses:
```bash
sudo ./00_pt-orc.sh --from 3
```

**One TLS endpoint, quick check**
```bash
sudo ./04_tls_scan.sh --host 203.0.113.10:443 --host-only --fast
```
**Internal**: see [section 14](#14-internal-subnet-workflow).

## 12. Tool inventory
"Mandatory" means: the script stops without it. "Optional" means: only its own check is skipped, and the report names it.
Install with `sudo apt install <package>`. The installed version of any package: `dpkg-query -W <package>`.

| Tool | Script | Purpose | Requirement | Package | Version |
|---|---|---|---|---|---|
| python3 | all | Rules, reports | Mandatory | `python3` | `python3 --version` |
| curl | 01-07 | Web requests, lookups | Mandatory in 02, 05, 07; needed for parts of 01 and 04 | `curl` | `curl --version` |
| dig | 01, 02 | DNS lookups | Mandatory in 02; most of 01 needs it | `bind9-dnsutils` | `dig -v` |
| jq | 02 | Reads lookup answers | Mandatory | `jq` | `jq --version` |
| whois | 02 | Ownership | Mandatory | `whois` | `whois --version` |
| traceroute | 02 | Network path | Optional | `traceroute` | `traceroute --version` |
| subfinder | 01 | Subdomains, passive | Optional | `subfinder` | `subfinder -version` |
| amass | 01 | Subdomains; off by default | Optional | `amass` | `dpkg-query -W amass` |
| theHarvester | 01 | Names from search services | Optional | `theharvester` | `theHarvester --version` |
| dnsx | 01 | Fast name resolution | Optional | `dnsx` | `dnsx -version` |
| httpx (ProjectDiscovery) | 01 | Which web servers answer; else curl | Optional | `httpx-toolkit` | `httpx-toolkit -version` |
| gobuster | 01, 05 | DNS brute force; directories | Optional | `gobuster` | `gobuster --version` |
| puredns, massdns | 01 | DNS brute force | Optional | see section 4 | `puredns --version` |
| dnsmap | 01 | Word list for DNS brute force | Optional | `dnsmap` | `dpkg-query -W dnsmap` |
| nmap | 02, 03, 04, 07 | Discovery, ports, services, ciphers | Mandatory in 02 `--discover`, 03, 07 | `nmap` | `nmap --version` |
| netdiscover | 02 | ARP discovery | Optional | `netdiscover` | `dpkg-query -W netdiscover` |
| naabu | 02, 03 | ARP discovery; fast TCP pass | Optional; mandatory in 03 if chosen | `naabu` | `naabu -version` |
| masscan | 03 | Fast TCP pass | Mandatory with `TCP_SCAN_TYPE="syn"` and `FAST_TCP_SCANNER="masscan"` | `masscan` | `masscan --version` |
| Metasploit | 03, 04 | Runs Nmap, stores results | Mandatory in 03; cipher check of 04 | `metasploit-framework` | `msfconsole --version` |
| PostgreSQL | 03, 04 | Database of Metasploit | Mandatory in 03 | `postgresql` | `psql --version` |
| enum4linux-ng | 03 | SMB, internal | Optional | `enum4linux-ng` | `dpkg-query -W enum4linux-ng` |
| mosquitto_sub | 03 | MQTT, internal | Optional | `mosquitto-clients` | `dpkg-query -W mosquitto-clients` |
| mongosh | 03 | MongoDB, internal | Optional | see section 4 | `mongosh --version` |
| openssl | 04 | Certificates, old protocols | Needed for the results of 04 | `openssl` | `openssl version` |
| testssl | 04 | Full TLS check | Optional; without it the check is limited | `testssl.sh` | `testssl --version` |
| ffuf | 05 | Directories, if gobuster cannot be used | Optional | `ffuf` | `ffuf -V` |
| whatweb | 05 | Technologies | Optional | `whatweb` | `whatweb --version` |
| wafw00f | 05 | Web filter detection | Optional, no request limit only | `wafw00f` | `wafw00f -V` |
| nikto | 05 | Web server checks, `deep` | Optional, no request limit only | `nikto` | `nikto -Version` |
| dirb | 05 | Word list for T05 | Optional | `dirb` | `dpkg-query -W dirb` |
| wpscan | 06 | WordPress review | Mandatory, with its database | `wpscan` | `wpscan --version` |
| redis-cli | 07 | Redis | Optional | `redis-tools` | `redis-cli --version` |
| mysql | 07 | MySQL | Optional | `default-mysql-client` | `mysql --version` |
| psql | 03, 07 | Reads the database; PostgreSQL check | Optional | `postgresql-client` | `psql --version` |
| snmpget | 07 | SNMP | Optional | `snmp` | `snmpget -V` |
| ldapsearch | 07 | LDAP | Optional | `ldap-utils` | `ldapsearch -VV` |
| Claude Code | `/pentest` | Assistant | Optional | see section 7 | `claude --version` |
| git, unshare | setup, tests | Clone; tests without network | Optional | `git`, `util-linux` | `git --version` |

Stages 08 to 15 have no tools here, because they are not implemented.

## 13. PostgreSQL and Metasploit
- Script 03 starts Nmap inside Metasploit and stores hosts and services in its PostgreSQL database, in a workspace named after the project.
- Before the first packet it checks the connection. Without a connection it stops, sends nothing, and says `mandatory dependency failed`.
- If the database is lost during a scan, the remaining commands are skipped, the report is still written, and the exit code is 1.
- Script 04 uses Metasploit for its cipher check. Scripts 01, 02, 05, 06 and 07 do not need it.
- User, password and database name are read from `/usr/share/metasploit-framework/config/database.yml`. You enter nothing in `pt-orc.conf`.

```bash
sudo systemctl start postgresql
sudo systemctl status postgresql --no-pager
sudo msfdb status
sudo msfconsole -q -x "db_status; exit"
```

## 14. Internal subnet workflow
Set `ENGAGEMENT_PROFILE="internal"` and `TARGET_SUBNETS="192.0.2.0/24"`, then `--init` and `--check`. Do not use Script 00 for the scans.

| Step | Command | Sends traffic |
|---|---|---|
| 1. Discover hosts | `sudo ./02_ip_analysis.sh --discover --range 192.0.2.0/24` | yes |
| 2. Sign a copy of `proposed_hosts.txt` | by the approver | - |
| 3. Check the list | `./02_ip_analysis.sh --check-approved ~/approved/hosts.txt` | no |
| 4. Make batches | `./03_comp_scan.sh --plan --hosts ~/approved/hosts.txt` | no |
| 5. Scan one batch | `sudo ./03_comp_scan.sh --targets-file <batch file>` | yes |
| 6. See the progress, repeat 5 | `./03_comp_scan.sh --status` | no |
| 7. Propose TLS endpoints | `./03_comp_scan.sh --tls-candidates` | no |
| 8. Sign a copy of `tls_proposed.txt`, then | `sudo ./04_tls_scan.sh --targets ~/approved/tls.txt` | yes |
| 9. Propose web endpoints | `./05_web_enum.sh --web-candidates` | no |
| 10. Sign a copy of `web_proposed.txt`, then | `sudo ./05_web_enum.sh --targets ~/approved/web.txt` | yes |
| 11. Only if 05 recognised WordPress | `./06_wpscan.sh --wp-candidates` | no |
| 12. Sign a copy of `wp_proposed.txt`, then | `sudo ./06_wpscan.sh --targets ~/approved/wp.txt` | yes |
| 13. Propose services | `./07_service_verify.sh --service-candidates` | no |
| 14. Sign a copy of `service_proposed.txt`, then | `sudo ./07_service_verify.sh --targets ~/approved/services.txt` | yes |

The plan of step 4 prints the names of the batch files (`batch_001.txt` and so on, in `evidence/<project>/03_batch_handoff/<time>/`).
If evidence folders belong to root, the commands without `sudo` need it too, only to write their files.

### Classification of hosts
| Class | Meaning |
|---|---|
| UP | The address gave a reliable reply |
| DOWN | No reply, **and** approved independent evidence for the same time |
| UNREACHABLE | A recorded "unreachable" or "prohibited" answer |
| UNKNOWN | Everything else, also silence. No reply is never DOWN |

A directly connected range is probed with netdiscover, naabu and Nmap; a range behind a router with Nmap only.
In an external test there is no discovery: the reports classify the fixed addresses from the port scans of 03.

### Signed lists
Always sign a **copy** outside `evidence/`:
```bash
mkdir -p ~/approved
cp evidence/<project>/02_ip_analysis/<time>/proposed_hosts.txt ~/approved/hosts.txt
```
The approver writes their own name in the copy. Never fill it in for somebody else.
```
# engagement: Demo-PTI-Jan2027
# approved-by: <name of the approver>
192.0.2.10
192.0.2.11
```
The lists for 04 to 07 hold `ip:port` lines. The list for 06 also has the line `# step: 06_wpscan`; keep every header line of a proposal.
A list is refused if it is unsigned, for another project, or holds a range, a duplicate, an excluded address or one out of scope.

### Batches
- A batch has 5 or 10 hosts. One command scans one batch; a second one is refused while one is running.
- States: PENDING, INTERRUPTED, INCOMPLETE, PARTIAL, COMPLETED. A completed batch is refused.
- UNKNOWN hosts need their own signed list: `--unknown-hosts <file>`.

## 15. Evidence and report folders
Below `scripts/`, or below `engagements/<project>/scripts/` for a project made with `/pentest`:
```
evidence/<project>/                     the record: never edit or delete
    01_dns_recon/<time>/                <domain>/ (tools/, hosts/), targets.txt of this run
    02_ip_analysis/<time>/              <ip>/, report; or discovery files (proposed_hosts.txt)
    03_batch_handoff/<time>/            batch plans and TLS proposals (nothing was sent)
    03_comp_scan/<time>/                <ip>/, _sweep/, _exports/, _msf/, _captures/, records/
    04_tls_scan/<time>/                 <ip>/<port>_<name>/, approved_endpoints.txt
    05_web_enum/<time>/                 <ip>/<port>[_<name>]/, not_in_run.txt
    06_wpscan/<time>/                   <ip>/<port>[_<name>]/
    07_service_verify/<time>/           <ip>/<port>_<tcp or udp>/, plan.json
    refused/  logs/  _INDEX/            refused starts; links to logs; generated index
    targets.txt  analyst_notes.txt      current addresses; your own remarks
results/<project>/                      reports: rebuilt from evidence, do not edit
    combined_review.txt
    scripts_used.txt
    01_DNS_Recon/                       complete_dns_scan.log, <domain>/
    02_IP_Analysis/                     complete_ip_analysis.log, <category>/<ip>.txt
        Host_Discovery/                 all_ips.txt, UP/ DOWN/ UNREACHABLE/ UNKNOWN/; internal: complete_discovery.log
    03_Comp_Scan/                       complete_comp_scan.log, <ip>/scan_result.txt; internal: batch_planning.log
    04_TLS_Scan/                        complete_tls_scan.log, <ip>/tls_result.txt
    05_Web_Enum/                        complete_web_enum.log, <ip>/web_result.txt
    06_WordPress/                       complete_wordpress.log, <ip>/wordpress_result.txt
    07_Service_Verify/                  complete_service_verify.log, <ip>/service_result.txt
```
- `<time>` is the start of the run. Dry runs and proposals of 05 to 07 are in `dryrun_<time>/`. A new run never overwrites an old one.
- Every tool start has a `.cmd` file (command, time, exit code) beside its `.out` and `.err` output.
- A step without a real run has a `status.txt` that says NOT TESTED.
- Write your remarks in `analyst_notes.txt`; they appear in the combined review after the next rebuild.
- Raw evidence is not masked. It can hold secrets. Check it before you share it.

A project made with `/pentest` also has these files in `engagements/<project>/`: `project.json`, `checklist.json`, `progress.json`, `workspace.json`, `evidence_hashes.json`, `notes/`,
`history/`, `reviews/`, `remediation/`, `summaries/`. `evidence/` and `results/` there hold only a pointer to the real folders.

## 16. combined_review.txt and scripts_used.txt
**Start with `combined_review.txt`.** It is the summary of the whole engagement:
- one section per step, 01 to 07, with the status of the latest run and the list of all runs;
- the recorded results with the evidence file they come from;
- scanner findings, marked as not verified;
- "Execution limitations": what was skipped, refused or failed, and why;
- your analyst notes. External tests also show the number of targets that are UP, DOWN, UNREACHABLE and UNKNOWN.

**`scripts_used.txt` proves what was started.** It has five separate parts:

| Part | Meaning |
|---|---|
| ACTUAL EXECUTIONS | Real runs. Only these sent traffic to targets |
| REFUSED OR DECLINED | Stopped before anything was sent, with the reason |
| OFFLINE RECLASSIFICATION | Saved records only |
| PLANNING AND TLS PROPOSALS | Nothing was sent |
| DRY RUNS | Nothing was sent |

| Word in a report | Meaning |
|---|---|
| NOT TESTED | No real run |
| PARTIAL, INCOMPLETE | Something is missing; the reason is given |
| SKIPPED | Not started, for example because a tool is missing |
| REFUSED | Not started, because it is not permitted |
| FAILED | Started, but without a usable result |
| `info` finding | An observation, for example an open port. Not a vulnerability |

## 17. Troubleshooting
| Message or problem | What to do |
|---|---|
| `Permission denied` at the start of a script | `chmod +x 0*.sh` |
| `This script must be run as root` | Start it with `sudo` |
| `bad interpreter` or `$'\r': command not found` | Windows line endings: `sed -i 's/\r$//' *.sh pt-orc.conf` |
| `PROJECT_NAME is empty` | Fill in section 1 of `pt-orc.conf` |
| Setup check failed, or the scope file is missing or old | `./00_pt-orc.sh --init && ./00_pt-orc.sh --check` |
| Outside the testing window | Check the dates with `./00_pt-orc.sh --check` and `date`. Change them only if the client agreed |
| `ENG_ALLOW_... is not 1` or REFUSED | The activity is not permitted. Ask the client before you change the flag |
| `mandatory dependency failed: Metasploit has no database connection` | `sudo systemctl start postgresql`, then `sudo msfdb init` if it never existed |
| The database of WPScan is empty | `sudo wpscan --update`; check: `sudo ls /root/.wpscan/db` |
| 05 or 07: `no verified Script 03 result` | Finish a run of 03 in the present testing window |
| 03 stops because of the tester address | Compare `TESTER_IP` with your real public address; check the VPN |
| Approved list rejected | Read the reason. Common: no name after `# approved-by:`, or another project name |
| Netdiscover and naabu skipped | Start with `sudo`; the range must be directly connected |
| Masscan finds nothing in a virtual machine | Keep `TCP_SCAN_TYPE="connect"`, or use a bridged network card |
| A report looks old | `python3 -I -B orc_results.py --project <project>` |
| `/pentest` is not known | Start `claude` in the main folder; `.claude/skills/pentest/SKILL.md` must exist |

Useful commands, all without traffic to a target:
```bash
./00_pt-orc.sh --check
command -v nmap msfconsole testssl wpscan                         # which tools are installed
ls -t evidence/<project>/logs/                                     # newest log first
less results/<project>/scripts_used.txt                            # why a run was refused
bash ../tests/run_tests.sh                                         # full offline test suite, takes some time
```
The last command works in `scripts/` of the repository only.

## 18. Authorisation, limitations and validation status

### Authorisation
- Have a signed agreement, a target list, dates and a contact person before you start. Enter them in `pt-orc.conf`.
- Discovery results are not authorisation. The client confirms every address.
- Intrusive checks, decoys, unlimited requests and outside services need the client's explicit approval.
- Keep `engagements/`, `evidence/`, `results/` and filled-in configurations out of Git and out of e-mail.

### Known limitations
- No exploitation, no authenticated web testing, no JavaScript execution, no IPv6 testing, no Active Directory, cloud, AI or fuzzing stage.
- UDP coverage is always a sample. `open|filtered` is not confirmed.
- 03 needs one TCP run that covers all current targets. It does not combine two runs.
- 05 tests only web services that 03 recorded. Internal tests use addresses, so a site that needs its host name is not seen.
- 05 with the default limit is always partial (T04, T06).
- 06 finds only plugins the pages show, unless `--deep` is used. Known vulnerabilities are matched by version, not tested.
- 07 has no check for Kafka, rsync and Kerberos. Telnet, MQTT and MongoDB are left to 03.
- Hosts that ignore all probes stay UNKNOWN.
- More: [CLAUDE.md](CLAUDE.md), section "Known limitations".

### Validation status (2026-12-29)
| Part | Tested so far |
|---|---|
| 00, 01, 02 IP analysis | Offline tests with stub tools |
| 02 host discovery | Offline tests; an earlier version also ran live in an isolated lab |
| 03, 04 | Offline tests with stub tools; earlier versions ran in an isolated lab, partly completed. The present version still needs a full live run |
| 05 | Offline tests and a test web server on the same computer |
| 06 | Offline tests; real WPScan against a test server with a made-up database. The WPScan online service was never used |
| 07 | Offline tests; real nmap, curl and redis-cli against test servers. Database, SNMP and LDAP clients were stubs |
| `/pentest` | Project tool tested offline. The first menus were checked by hand; the newer ones were not used in a session yet |
| 08 to 15 | Not implemented, not validated |

"Offline" means without any network and with synthetic data. These tests show that the rules work. They do not prove detection quality on real systems.
**Run the framework in a lab before the first client engagement.**

### More documentation
| File | Content |
|---|---|
| [docs/operations.md](docs/operations.md) | Options, projects, tests |
| [docs/workflow.md](docs/workflow.md) | Approvals and list formats |
| [docs/design.md](docs/design.md) | How the scripts work inside |
| [docs/legacy_stages.md](docs/legacy_stages.md) | Why stages 08 to 15 are blocked |
| [CLAUDE.md](CLAUDE.md) | Project rules, limitations, open work |
