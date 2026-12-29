# Design notes

## Layout
Scripts 00-05, the shell libraries, `pt-orc.conf`, `config/` and `rules/` stay in `scripts/`: each file finds the others from
its own location, and evidence and results are created there too.

| Folder | Holds |
|---|---|
| `scripts/orc_*.py` | Entry points, a few lines each: they start the module of the same name. The shell scripts, `/pentest` and the documented commands use them |
| `scripts/python/` | The Python code. `CODE` is this folder, `HERE` is `scripts/` |
| `scripts/python/report_builders/` | The report builders |
| `scripts/reference/` | Unchanged copies of Scripts 05-15 of an earlier project: read-only, not executable, called by nothing, blocked by the `pt-orc.conf` beside them (docs/legacy_stages.md) |

`orc_core.py` and `orc_assist.py` have no entry point: only other modules import them. A new command needs an entry point.

## Reports
`orc_results.py` is the coordinator. It runs at the exit of each step or by hand, offline, and only reads evidence.

| Part | Holds |
|---|---|
| `report_builders/common.py` | `ReportBase`: evidence access, run status, refusals, findings, masking, complete logs |
| `report_builders/ip_analysis.py` | `IpAnalysisReport`: steps `02` (external IP analysis) and `02D` (subnet discovery) |
| `report_builders/dns_recon.py` | `DnsReconReport`: step `01` (DNS recon) |
| `report_builders/comp_scan.py` | `CompScanReport`: step `03` (scan results per host), batch progress, batch plans and TLS proposals |
| `report_builders/tls_scan.py` | `TlsScanReport`: step `04` (TLS results per host, one part per endpoint), approved endpoint lists |
| `orc_tls_findings.py` | Rules for TLS findings, grade and coverage; `tls_scan.py` reaches it through `tls_mod()` of `common.py` |
| `report_builders/web_enum.py` | `WebEnumReport`: step `05` (web results per host, one part per endpoint), what a run left out |
| `orc_results.py` | `Builder(ReportBase)`: `combined_review.txt`, `scripts_used.txt`, publishing |

A builder is given the coordinator's object and registers its steps (`steps = {step: method}`). It also answers
`owns_run` (is this folder my kind of run?) and `broken_sources` (what did the script record as failed?).
All builders share one list of problems, used evidence files and output files, so the combined review stays complete.

### What the reports of Scripts 03 and 04 keep apart
| Issue | Rule |
|---|---|
| R1, T3, T4 | An approved, listed or started endpoint is not a result. "Completed" needs readable output, a final status per command and a finished run |
| T1 | A finding shows its recorded address, port and name; a missing one is not guessed |
| T2, R6 | The last completed result stays visible with run and date. Later unfinished runs stand apart |
| R2 | A TLS check older than a finished batch or a newer check is NOT CURRENT |
| R3, R4 | A missing, a damaged and an empty record are three things, also in an engagement with plans only |
| R5, R12 | A run or an Nmap line belongs to a host only through a record that names the host |
| R7 | The database export and the Nmap files of a run disagree: conflict, both sources shown, not counted as open |
| R8 | A tester-side flag holds for the hosts and the run it was recorded in; without hosts it is uncertain and excludes nothing |
| R9, R10 | Every host file says how its runs ended, which phases ran, and whether the overall coverage is complete |
| R11 | A command recorded as `ok` without a complete result is NOT FULLY TESTED |
| R13 | A refusal before the run folder exists is listed with its step |

`file_runs` in `comp_scan.py` assigns a file to a run through `files.txt`, the command that wrote it, or the run ID in its name.
Comparisons and coverage come from `orc_scan_evidence.py`; the builder only words them. These rules change reports, not scans: what the
helpers still count differently is under "Known limitations" in CLAUDE.md.

### DNS counts (Script 01)
`dns_records` accepts a line only if it has the form of its record type; `dns_lookups` counts the lookups that failed.
TXT is free text, so only the exact messages of Script 01 and dig are left out there. Records are collected over all
runs; failed lookups are taken from the latest run that saved the file. When Script 01 changes a message, change
`FAILED` and `NEGATIVE` in `dns_recon.py` too.

## Evidence folders
Every file a run writes lies in `evidence/<project>/<step>/<run>/`. The folder of one address or domain is in there too.
- Shell: `orc_ip_dir <run folder> <ip> [sub]` and `orc_domain_dir <domain folder> <host>` (`orc-data-lib.sh`). Both refuse to work without a run folder.
- Reports: `host_dirs(run, <old name>)` in `common.py` gives the folder of every address of one run, today's place or the older one.
- `files.txt`, `evidence_hashes.txt` and `tests.tsv` hold paths relative to `evidence/<project>/`, in both layouts.
- `stage_catalogue.json`: `new|old` names the two places of a file.
- Beside the steps stay only what belongs to no single run: `targets.txt` (the current hand-over from 01 to 03, a copy is in the run), `refused/`,
  `logs/` (links), `_INDEX/`, `analyst_notes.txt`.
- A new step uses `<step>/<run>/<ip>/` as well. Do not add a new place beside the steps.

## TLS findings, grade and coverage
Rules: `orc_tls_findings.py`. Script 04 uses them when it writes `findings.jsonl`; the reports and `/pentest` apply them to older runs, whose files stay as they are.

| Subject | Rule |
|---|---|
| Overall grade | A rating of the whole endpoint. Shown under OVERALL TLS GRADES, in the host report and in `summary.md`; never a finding |
| Certificate | Per endpoint one finding for trust and names, one for validity, one for key and signature. Severity: the highest of the parts. A single observation of Script 04 keeps its own title |
| Description | A sentence with the check and its recorded result. testssl alone says only "T" or "3650 days" |
| Same certificate | Endpoints with the same SHA-256 are listed together; their findings stay per endpoint |
| Coverage | Four checks per endpoint: completed, PARTIAL, FAILED or NOT TESTED, with the reason. testssl exit codes from 242 are errors of testssl itself |
| crt.sh | An outside service. A failed lookup is shown, but it is no gap in the test of the endpoint |

## Script 03 scan phases
`--phase all` runs tcp, udp, enum, report. In internal mode an ARP check of the same targets comes first
(`RUN_DISCOVERY=1`). It never covers more than the approved batch.

1. **Fast TCP pass**: masscan, naabu or db_nmap (`FAST_TCP_SCANNER`). `TCP_SCAN_TYPE=connect` always uses db_nmap.
2. **Deep TCP pass**: versions and default scripts on the open ports plus `BASELINE_PORTS`.
3. **Common-port script sweep**, then OS fingerprinting (not with connect scans).
4. **UDP**, then service enumeration per host, then the report.

## Host status of an external test
Subnet discovery (`--discover`) stays internal only. For an external test the reports classify the fixed addresses from the saved port scans of
Script 03; nothing is sent. `reply_records` (`orc_scan_evidence.py`) turns port states into the records that `orc_subnet.classify` reads, so
there is one set of rules. `IpAnalysisReport.host_status` writes the lists to `02_IP_Analysis/Host_Discovery/` and the counts to the top of
`combined_review.txt`.

| Record | Counts as |
|---|---|
| Open TCP port, open UDP port, UDP port-unreachable of the host | a reply: UP |
| Only closed TCP ports (resets) | ambiguous: UNKNOWN, as in a discovery |
| Host or network unreachable or prohibited, no port answered | UNREACHABLE |
| The same beside an open port | UP; the prohibited ports are a firewall rule |
| Port open on every target and flagged as tester-side | no reply |
| "Host is up" | never used: Script 03 scans with `-Pn`, which assumes it |
| Silence, a failed scan, no scan | UNKNOWN. DOWN stays 0: it needs approved independent evidence |

- Used are the runs whose `scan_context.json` says external. A project with a subnet discovery keeps its own lists.
- There is no `complete_discovery.log`: no discovery ran. The scan output is in `03_Comp_Scan/complete_comp_scan.log`.
- Targets: `TARGET_IPS`, `TARGET_SUBNETS` and what the runs recorded. Of a range larger than /22 only addresses with a record are listed.

## Script 03 preflight and lost database
`preflight` runs after the scope, window and permission checks and the prompt, before anything is sent. Its checks are local.
It installs and starts nothing.

| Kind | What | If missing |
|---|---|---|
| Mandatory | nmap, msfconsole; masscan or naabu when the first TCP pass uses it; curl or dig when `TESTER_IP` is set; the connection of Metasploit to its database (`db_status`) and its workspace | The run stops with exit 1. `refused.txt` holds the exact reason. Nothing was sent, no command is recorded, the step stays NOT TESTED |
| Optional | enum4linux-ng, mosquitto_sub, mongosh (`OPTIONAL_TOOLS`), each only if its checks are permitted; psql | A limitation; everything else runs |

- `db_status` decides, not psql: psql only gives the exact cause and is said once. `--phase report` needs neither.
- A dry run names missing tools and does not contact the database.
- If the database is lost during a run, the command gets `FAILED: Metasploit lost its database, ...`. Every later command and phase is
  `SKIPPED` with that command named, the report is still written, and the script ends with exit 1 (`MSF_LOST`).
- A phase is listed in `# Phases:` only with a result (`_phase_ran`): not when all it started failed, when no port scan told the open ports,
  or when the run was stopped in it. Refused checks, missing optional tools and exports do not decide. A batch with such a phase is INCOMPLETE.
- A run is `failed` when no assessment command succeeded. The self-test, the ARP check, imports and exports are no assessment (`role` in `comp_scan.py`).

## Script 05 web enumeration
| Subject | Rule |
|---|---|
| Endpoints | `orc_subnet.web_services` reads them from the Nmap files. "identified": the service answered; "inferred": Nmap's guess from the port number |
| External | Only a run of 03 that `orc_scan_evidence.py prior` accepts. A name counts while it is authorised and resolves to that one address |
| Internal | `check-web`: signed list, in scope, not excluded, web evidence in a completed or partial batch of the current window, scan file unchanged |
| Held back | Tester-side port, not open in every record, also seen as another service, changed file. Named in the proposal and in `not_in_run.txt` |
| Proposal | `--web-candidates` is stored as a dry run, so no report can take it for a scan. Endpoints with a result are not proposed again |
| Limit | Per endpoint. 6500 = the usual word list (4613 words) plus the other tests. The word list gets 80 % of what is left, the rest checks its hits |
| Redirects | Never followed to another scheme, host or port |
| Missing pages | Compared with the answer for a path that cannot exist, so a site that answers 200 for everything gives no false hits |
| Answers | Kept in `raw/` (mode 600), never copied into reports: they may hold secrets |
| Script 00 | Does not start 05: its profiles (`PROFILE_STEPS_*`) hold steps 1-4. The stage catalogue names the profiles of 05 |

## Script 06 WordPress review
| Subject | Rule |
|---|---|
| Sites | `orc_wordpress.py sites`: finding "CMS or Framework Recognised" with WordPress in a finished run of 05, current window, same test type, hashes of its records fit. The newest finished check decides |
| Keeping to the target | WPScan follows redirects and has no option against it. `orc_scope_proxy.py` connects only to the authorised address and port, looks up no name, refuses the rest and writes `blocked.tsv`. With a token wpscan.com:443 is open too |
| One run per site | `ap,at,cb,dbe` with passive detection of plugins and themes; `u1-10` with CREDENTIAL_TESTS; `--deep`: `p,t,tt` with guessed folders. JSON output, no update, time limit |
| Checks | scan, exposed, users, vulns: each judged by its own section of the JSON. Missing section: FAILED or PARTIAL with the reason of WPScan |
| Token refused or service down | WPScan then drops the whole scan. That record is kept as `wpscan_with_token`, the scan is repeated without the token and only the check of known vulnerabilities fails |
| Severity | Known vulnerabilities: highest CVSS score, medium without one, `info` if the version is unknown; always "matched by version, not tested". Something WPScan is not 100% sure of: `info`, to check by hand |
| Not taken over from the earlier project | Login with admin/admin, multicall, about 30 guessed paths (05 has them), severity of a plugin without a version, own detection of WordPress |

## Script 07 service verification
| Subject | Rule |
|---|---|
| Services | `orc_services.py targets`: open ports from Nmap files of an accepted run of 03 (external) or of completed or partial batches of the current window (internal), with a hash that still fits |
| Choice of checks | By the service name or product Nmap wrote. A usual port alone counts only for a web interface or a guessed name; the answer then decides |
| Held back | Tester-side port, not open in every record, recorded as services of different kinds, out of scope. Named in `not_in_run.txt` |
| Saved output | If the files of 03 hold the output of every Nmap script of a check, it is judged as it is (source "Script 03, nothing sent"), whatever the permissions are now |
| Permission | Second last value in `CHECKS`. A test compares the Nmap scripts with the lists of Script 03: none may need less there than here |
| Outcome | ok: an answer that allows a conclusion. PARTIAL: an answer that does not. FAILED: no usable answer. SKIPPED: client not installed. REFUSED: permission |
| Refusal by the server | An answer, so the check is completed without a finding |
| Requests | One per check (LDAP: two; a web interface: a second one when the first scheme fits not). PING, version page, `SELECT 1`, one SNMP value, three LDAP names, one directory list |
| Not taken over from the earlier project | Metasploit text as proof, version-only findings, hash capture (IPMI), guessed tokens (Vault), heap dumps, writing to Tomcat, relay tests, web and TLS checks |

## Script 03 permissions and command records
Every Nmap script goes through `run_rc_scan`, every other service tool through `run_service_tool`. Never call a tool
directly: these two check the permission, the tool, the dry run and the result in one place.
- `SERVICE_ENUM`: every Nmap script (also `-sC`) and the enumeration phase. Port, version, OS and UDP scans need only `PORT_SCAN`.
- `CREDENTIAL_TESTS` too: logins, anonymous access, user enumeration, authentication bypass, enum4linux-ng, MQTT and
  MongoDB clients. Without it `-sC` runs without the default scripts that log in (`NSE_DEFAULT_NO_LOGIN`).
- `DOS_RISK` too: scripts Nmap files under intrusive or exploit.
- The last two count only when set to 1 (`orc_explicitly_allowed`). A script in none of the three `NSE_*` lists is refused.

| Status in `commands.tsv` | Meaning |
|---|---|
| `ok` | Ran and gave a usable result |
| `exit N`, `TIMEOUT after Ns` | Ran and failed, or was stopped |
| `FAILED: <reason>` | Exit 0 without a usable result, e.g. no finished Nmap file, failed import |
| `COMMAND NOT FOUND: <tool>` | Not installed; exit 127 |
| `SKIPPED: <reason>`, `REFUSED: <permission>` | Never started; neither a failure nor a test |
| `DRY-RUN` | Planned only |

The exit column always holds the real exit code; it can differ from 0 with `ok` (a listener stopped by its timer, or
MongoDB answering "login required"). msfconsole exits 0 whatever happens to nmap, so nmap's `.nmap` file decides.
A command that failed, timed out or had no tool leaves its host PARTIAL in the batch progress (`command_gaps`).
If that was all a phase started, the phase is not listed as run and the whole batch is INCOMPLETE: it proposes no TLS endpoints and is run again.

## Script 03 evidence: where scan data may come from
Rules: `orc_scan_evidence.py`. The shell only calls it.
- `check_prior_scan` runs before anything is sent. It takes the newest earlier run that passes every test in `objection()`.
  Each run passed over is logged with its reason.
- `_scan_files` is the only way to find saved scan files: those written by this run, plus those of the accepted run.
- A phase without its own TCP scan starts with a new, empty workspace, so it reads the saved files, not the database.
  A database that does not know a host gives no answer; it does not mean the port is closed.
- If the old workspace cannot be archived, the run stops: its ports would pass as new results.

## Script 03 coverage and services
`host_coverage` reads the command records and the Nmap files. `scan_result.txt` (COVERAGE OF RUN) and `summary.md` show it.
- Only a finished scan counts as tested. "Not shown" ports get a state only if Nmap named a single hidden state.
- Service: identified (version probe matched), inferred (name from the port number, `?` in Nmap), or unidentified.
- The Metasploit export is compared with the Nmap files per host, port and protocol. Differences are listed, not resolved.
- Runs without `scan_context.json` have no COVERAGE OF RUN part; their status, phases and conflicts are shown.

| Finding type | Needs | Severity |
|---|---|---|
| open port only | An open port, service not identified or another one | info |
| observed exposure | The expected service, identified by its reply | medium or high; not a vulnerability |
| confirmed vulnerability | A check that showed the flaw (today: MongoDB lists its databases without a login) | critical |

Coverage gaps are listed in `KNOWN_GAPS`; keep them current when the scans change.

## Data sources, in this order
Metasploit database, exported CSV, gnmap files, configured scope. Do not reorder: it can widen the scope or
weaken the evidence.

## Tiers
| | ghost | normal | loud | evasion |
|---|---|---|---|---|
| Nmap timing | T2 | T3 | T4 | T1 |
| Max rate | 100 | 2000 | 5000 | 5 |
| Host timeout | 10m | 5m | 2m | 30m |

## Details that are easy to break
- masscan and naabu results are imported after all jobs finish; parallel imports lock the database.
- The database is reached over TCP at 127.0.0.1, because socket login fails as root.
- testssl needs `--warnings batch`, or it waits for input on ports without TLS.
- OpenSSL 3 has no SSLv2/SSLv3 client; Script 04 checks what the local version offers first.
- Batch planning is handled in Script 03 before its run folder is created, so a plan can never look like a scan.

- A run counts as started only after `orc_run_started`. Put new checks before that call, so that a refusal is
  recorded as one; put nothing that sends traffic to a target before it.

## Projects
`orc_projects.py` keeps `engagements/<name>/`. The scripts are unchanged: they find evidence through `PROJECT_NAME`, not through this folder.

| Part | Rule |
|---|---|
| `project.json` | Name, type (the profile at creation), label, creation date. Written once, never changed or repaired |
| `checklist.json` | The profile and the tracked stages now: default (the stages of the profile, worked out each time) or custom (a list). Replaced only after confirmation; each change is an event in `history/`. A damaged one moves there at the next change |
| `progress.json` | Rebuilt from the evidence with the rules of the report builders; new only when something changed. A damaged one moves to `history/` |
| `notes/`, `history/` | Notes from the creation; one file per event |
| `reviews/` | One numbered file per human review decision, made with the first one. Files are only added, never changed or removed |
| `remediation/` | One numbered file per status a person gave a finding; the same code and rules as `reviews/` |
| `summaries/` | Saved summaries, a new file each time |
| `evidence_hashes.json` | SHA-256 of the files of finished runs, taken when they are first seen. A later difference is reported and never accepted |
| `scripts/`, `workspace.json` | Copies of Scripts 00-04 and their modules with a `pt-orc.conf`, evidence, results and state of its own; the SHA-256 of each copy. Made once, in one step |
| `evidence/`, `results/` | `LOCATION.txt` with the real folder. No link and no copy: two evidence folders could disagree |

- The name must survive the scripts' slug rule unchanged, so one name means one evidence folder. Upper and lower case count as the same.
- Creation builds a hidden folder and renames it; other files are replaced through a temporary file in the same folder. Both under a lock.
- No link is followed. Metadata, evidence or results that name another project are refused as a whole.
- `/pentest` hands typed text over in `engagements/.request.json`, which is removed when read. The command never contains typed text.
- The dashboard is made at each look from the records and is not stored. Run states come from the report builders; a latest run
  without an end marker or without a log is UNVERIFIED: it may still be running. INTERRUPTED needs proof: the last command was stopped by a signal. Run counts name how each run ended.
- `history/` knows every latest run that was ever recorded. If its folder is gone, the stage says EVIDENCE MISSING at every look and is UNVERIFIED (or
  INCOMPLETE when other runs exist); it never falls back to NOT TESTED. The Git commit saved with each event is that of the folder at that moment,
  no proof of the version that ran: the scripts do not record it.
- The files a finished run always leaves stand in `rules/stage_catalogue.json`. A missing one makes the stage INCOMPLETE. Runs of older script
  versions may never have had some of them.
- These rules hold for the dashboard and the stage review. The report texts keep their own words, so a report can say INTERRUPTED where the
  dashboard says UNVERIFIED.
- A review record can name one stage (`stage`). It is compared with the progress and the reports of that stage only.
- A review record holds project, number, time with zone, status (`pending`, `reviewed`), reviewer, remark, the progress on record at that time and
  the SHA-256 of the record before it. The newest record gives the status. If that one cannot be read, the status is UNKNOWN; an older one never
  takes its place. A gap in the numbers is MISSING, a hash that differs CHANGED, a record of another project FOREIGN and not shown.
- The configuration check on the dashboard compares name and type with `PROJECT_NAME`, `ENGAGEMENT_PROFILE` and `MODE`. The file is read by
  `orc_core.read_conf`, never executed or changed. The profile must be the same; `network` has none, so UNKNOWN.
- No script reads `reviews/`, and a decision changes no progress.
- `orc_assist.py` holds what goes beyond the folder. It has no scan rule of its own: states and gaps come from the report builders, the stages of a
  profile from `orc_stages.py`. A report is checked by building it again in memory and comparing the text.
- `orc_stages.py` joins two sources: 01 to 04 of a profile from `PROFILE_STEPS_*` in `pt-orc.conf`, names, purposes and the profiles of 05 to 15 from
  `rules/stage_catalogue.json`. Applicability, availability, selection, recorded status, evidence and review are separate statements. 08 to 15 are
  REFERENCE ONLY where a copy exists in `scripts/reference/`, else NOT IMPLEMENTED; their old records are UNVERIFIED and not read.
- Internal mode: 01 and 02 are applicable "only if needed", because a subnet starts with 02 `--discover` (docs/workflow.md).
- `state/` is shared by all projects. `StateStore` reads only the records of its engagement.
- The profile of a project is one of the nine of `ENGAGEMENT_PROFILE`, or `network` for older projects (PROFILE UNDEFINED, never mapped to another
  one). It sets no permission and does not configure a scan.
- `orc_workspace.py` makes the scripts folder of a project. The scripts find everything from their own folder, so a copy is a separate installation and
  no script is changed. `orc_projects.home(name)` is the one place that decides where the records of a project are: its own folder, else `scripts/`.
- `pt-orc.conf` is executed by the shell, also as root. A typed value passes a list of allowed characters and the rules of `orc_setup.validate` first.
  Targets, permissions and tester addresses start empty, never from the foundation. The scope file is made by `--init` only.
- Completed compares the records with `progress.json` and names what is new. A report changed by hand is never replaced by it.
- Not in the copy: the project tool, the reference scripts, `scope_authorised.json`, evidence and results. Projects made before keep `scripts/evidence/<name>/`.

## Guided review of saved reports
The review part of `/pentest` covers the intake and the reading: assessment type, label or project, one report at a time, a review card in the chat. It reads
`results/<project>/` only, writes nothing and starts nothing. It is not `00 --guided`, which runs approved actions.

Decisions about a whole project or one stage are saved (see Projects). **Proposed, NOT IMPLEMENTED:** the screens below, with a decision per report and the
hashes of the reports that were read.

| Screen | Shows | Person does |
|---|---|---|
| 1. Engagement | Engagements with saved evidence; at first synthetic ones only | Selects one from the list; nothing is typed |
| 2. Overview | Recorded assessment type (external or internal), status of each step, time of the last rebuild | Selects a report of 01-07 |
| 3. Report | The saved file, and the evidence paths it names | Reads |
| 4. Coverage | Tested, not tested, refused, partial; execution limitations; the "Pending analyst verification" list | Reviews the open questions |
| 5. Decision | A summary of what is still open | Requests human review, or stops |

Rules:
- The assessment type is shown as recorded (today only `mode` in `scan_context.json` of Script 03). Otherwise the screen
  says "not recorded" and does not guess it from addresses or folder names.
- A missing file, a damaged record and an empty result are three different things and are shown as such.
- The decision record would hold: engagement, reports read with their hashes, open questions, decision, name, time. It goes in
  a file of its own. Evidence, results and `analyst_notes.txt` are not changed.
- If a report changed after the decision (other hash), the decision is shown as outdated.

**A recorded decision is not a permission.** "Request human review" and "stop" change nothing about what may be sent. New traffic
still needs the scope file, the testing window, the `ENG_ALLOW_*` flags and, for a subnet, a list signed with `# approved-by:`, each
checked by the scripts themselves. Approval is never taken from:
- a URL, address or name that someone typed;
- an earlier approval, also not for the same host, list or engagement;
- silence, a timeout, a closed window or an empty answer. These count as "stop".

Example 1, missing evidence (fictional):
```
Engagement : Example_Internal     Type: internal (recorded)
Report     : 04 TLS assessment    Latest run: 2027-01-06 10:00, completed
Coverage   : 3 endpoints approved, 2 with a saved result
Open       : 192.0.2.3:443 - NOT ASSESSED, no record was saved. This is not a clean result.
Decision   : [R] request human review   [S] stop
```
With R the open question is stored with the decision. The endpoint is not tested again.

Example 2, approval pending (fictional):
```
Engagement : Example_Internal     Type: internal (recorded)
Report     : 03 Batch planning    Last TLS check: 2027-01-06 14:00
Coverage   : 2 TLS endpoints proposed, 0 approved
Open       : tls_proposed.txt has an empty "approved-by:" line. APPROVAL PENDING
Decision   : [R] request human review   [S] stop
```
There is no "approve" key. The approver signs a copy of the list outside this screen, and Script 04 checks that copy.
An approval for an earlier list does not count for this one.

## Before changing Script 03
Does it widen the scope, change what counts as a live host or an open port, change how later phases find earlier
evidence, or change the database import? If so, it needs approval and new tests.
