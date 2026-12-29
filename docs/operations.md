# Operations

Run everything from `scripts/`. Settings come from `pt-orc.conf`; options are only for one run.

## 00_pt-orc.sh
| Option | Effect |
|---|---|
| `--init` / `--check` | Write / validate the scope file |
| `--profile <type>` | Use another test type for this run |
| `--only N`, `--from N`, `--skip N` | Choose steps 1-4 |
| `--dry-run` | Nothing is sent |
| `--yes` | Skip prompts; the scope gate still applies |
| `--guided` | External only: approve recommended actions one by one |

Do not use 00 to run an internal subnet engagement: Script 03 needs one approved batch per command.
A full `--dry-run` before any real run stops at step 4: there are no recorded targets for it yet.
In the summary, `REFUSED` means the step was declined or not permitted and tested nothing.

## 01_dns_recon.sh (root)
`--dry-run`, `--yes`, `--skip-active` (passive sources only), `--append` (add to targets.txt)

## 02_ip_analysis.sh
| Option | Effect |
|---|---|
| none | Ownership and reputation of the IPs from 01 and `TARGET_IPS` |
| `--targets "ip ip"` | Only these IPs, still scope-checked |
| `--discover [--range CIDR]` | Internal host discovery (root for ARP) |
| `--resume` | With `--discover`: finish an interrupted run, Nmap only |
| `--offline` | With `--discover`: classify saved records, send nothing |
| `--records <xml>` | With `--discover`: add saved Nmap records |
| `--down-evidence <csv>` | With `--discover`: approved evidence for DOWN |
| `--check-approved <file>` | Check an approved UP list; sends and writes nothing |
| `--check-approved-unknown <file>` | The same for an approved UNKNOWN list |
| `--dry-run`, `--yes` | Plan only; skip the prompt |

## 03_comp_scan.sh
| Option | Root | Effect |
|---|---|---|
| `--plan --hosts <file> [--unknown-hosts <file>]` | no | Split approved hosts into batches |
| `--status` | no | PENDING, INTERRUPTED, INCOMPLETE, PARTIAL or COMPLETED per batch |
| `--tls-candidates` | no | Propose endpoints for Script 04 |
| `--targets-file <batch>` | yes | Scan one planned batch |
| `--phase tcp\|udp\|enum\|report\|all` | yes | One phase; `--continue` runs the later ones too |
| `--tier ghost\|normal\|loud\|evasion` | yes | Speed; refused on an approved subnet batch |
| `--reuse-workspace`, `--masscan-only`, `--dry-run`, `--yes` | yes | As named |

The first three send nothing and cannot be combined with scan options.
A dry run contacts nothing: no target, no public-IP lookup, no database. It plans from an accepted earlier run; without one,
checks that depend on open ports are missing from the plan.
`--phase enum` needs a finished TCP scan of the same targets in the current testing window. If it is refused, the reason names
the runs that were passed over; `--phase tcp --continue` does everything in one command. `--reuse-workspace` is only needed to
keep adding to the same workspace, and is refused if that workspace holds anything else.
Before a scan, check the database of Metasploit: `sudo msfconsole -q -x "db_status; exit"` must say "Connected to msf". If not, start PostgreSQL
yourself (`sudo systemctl start postgresql`); no script starts it. Without it, or without a mandatory tool, Script 03 stops before the first
probe and the reason starts with "mandatory dependency failed". A missing optional tool is only a limitation (docs/design.md).
Set `ENG_ALLOW_CREDENTIAL_TESTS=1` or `ENG_ALLOW_DOS_RISK=1` only when the client approved those checks; see `pt-orc.conf`.
Without `SERVICE_ENUM` a batch stays INCOMPLETE, because its enumeration phase never runs.
If evidence folders were created with `sudo`, planning needs `sudo` too, only for write access.

## 04_tls_scan.sh (root)
`--targets <file>`, `--host <ip:port>`, `--host-only`, `--fast`, `--dry-run`, `--yes`.
A subnet engagement accepts only `--targets` with an approved list.

## 05_web_enum.sh
| Option | Effect |
|---|---|
| `--web-candidates` | Internal: propose web endpoints; sends nothing, needs no root |
| `--targets <file>` | Internal: the signed list, mandatory. External: choose from the evidence |
| `--host <value>` | External: only this address, name or URL, if it is in the evidence |
| `--profile quick\|standard\|deep` | T01-T04; without T06, T10, T11 (default); all 18 tests |
| `--only-test N`, `--skip-test N` | Choose tests; one number per option |
| `--max-requests N` | Limit per endpoint, default 6500 (`WEB_MAX_REQUESTS`). 0 = none, only with the approval of the client; needed for wafw00f and Nikto |
| `--tier`, `--wordlist`, `--ext`, `--intercept-proxy`, `--dry-run`, `--yes` | As named; see the head of the script |

Before a run: `curl` and `python3` are mandatory; `sudo apt install gobuster ffuf whatweb wafw00f nikto dirb` for the optional tools and the word list.
Script 03 must have a finished run in the current testing window, `./00_pt-orc.sh --check` must pass. Use `sudo` when the evidence folders belong to root.
External: `sudo ./05_web_enum.sh --dry-run`, read the endpoints and the number of requests, then the same command without `--dry-run`.
Internal: `./05_web_enum.sh --web-candidates`, copy `web_proposed.txt` out of the evidence folder, the approver signs the copy, then
`sudo ./05_web_enum.sh --targets <copy> --dry-run` and the same command without `--dry-run`.
Afterwards: `results/<project>/combined_review.txt`, section 05, names every endpoint and every test that is not complete.

## 06_wpscan.sh
| Option | Effect |
|---|---|
| `--wp-candidates` | Internal: propose WordPress sites; sends nothing |
| `--targets <file>` | Internal: the signed list, mandatory. External: choose from the evidence |
| `--host <ip, ip:port or name>` | External: only this site, if it is in the evidence |
| `--deep` | Also guess folders of popular plugins and themes: some thousand requests per site, needs `WEB_MAX_REQUESTS=0` |
| `--dry-run`, `--yes` | Show the plan, send nothing; skip the question |

Before a run: `wpscan` and `python3`. Fill the database of WPScan once for the user that starts the script: `sudo wpscan --update` (it asks data.wpscan.org, sends nothing to a target);
check with `sudo ls /root/.wpscan/db`. Script 05 must have a finished run in the current testing window that recognised WordPress; `./00_pt-orc.sh --check` must pass.
External: `sudo ./06_wpscan.sh --dry-run`, then the same command without `--dry-run`.
Internal: `./06_wpscan.sh --wp-candidates`, copy `wp_proposed.txt` out of the evidence folder, the approver signs the copy, then `sudo ./06_wpscan.sh --targets <copy>`.
Known vulnerabilities: only with a token (`WPSCAN_API_TOKEN`, https://wpscan.com/register) and `THIRD_PARTY_OSINT`; names and versions of plugins then go to wpscan.com.
Afterwards: `results/<project>/combined_review.txt`, section 06, names every site and every check that is not complete.

## 07_service_verify.sh
| Option | Effect |
|---|---|
| `--service-candidates` | Internal: propose services; sends nothing |
| `--targets <file>` | Internal: the signed list, mandatory. External: choose from the evidence |
| `--host <ip or ip:port>` | External: only this address, if it is in the evidence |
| `--only-check <name>`, `--skip-check <name>`, `--list-checks` | Choose checks; show them with the permission they need |
| `--dry-run`, `--yes` | Show the plan, send nothing; skip the question |

Before a run: `nmap`, `curl` and `python3` are mandatory. Optional clients: `sudo apt install redis-tools default-mysql-client postgresql-client snmp ldap-utils`.
Script 03 must have a finished run in the current testing window, `./00_pt-orc.sh --check` must pass. PostgreSQL and Metasploit are not needed for 07 itself.
External: `sudo ./07_service_verify.sh --dry-run`, read which checks send something, then the same command without `--dry-run`.
Internal: `./07_service_verify.sh --service-candidates`, copy `service_proposed.txt` out of the evidence folder, the approver signs the copy, then
`sudo ./07_service_verify.sh --targets <copy> --dry-run` and the same command without `--dry-run`.
Anonymous access and logins without a password: only when the client approved them. Set `ENG_ALLOW_CREDENTIAL_TESTS="1"`, then `--init` and `--check` again.
Afterwards: `results/<project>/combined_review.txt`, section 07, names every service and every check that is not complete.

## Exit codes of 01-07
| Code | Meaning |
|---|---|
| 0 | The script reached its end; read the report for partial results |
| 1 | Refused by a check (also a missing mandatory dependency), failed, or stopped because Metasploit lost its database |
| 3 | Declined at the prompt, or the activity is not permitted (`ENG_ALLOW_*=0`) |

The reason for a refusal is in `scripts_used.txt`, section REFUSED OR DECLINED.

## Results
Start with `results/<project>/combined_review.txt`. Rebuild offline:
`python3 -I -B orc_results.py --project <name>`

External test: the top of the review shows the number of targets and how many are UP, DOWN, UNREACHABLE and UNKNOWN, from the port scans of
Script 03. The lists are in `02_IP_Analysis/Host_Discovery/` (rules: docs/design.md).

## Projects
Use `/pentest` in a Claude Code session. `python3 -I -B scripts/orc_projects.py` in a terminal offers the four choices of the first table only,
with the checklist question.

| Choice | Effect |
|---|---|
| Create new project | Asks name, profile, reference label, notes, checklist (default, custom, view all stages); shows a preview; saves only after confirmation; then opens the project menu |
| Resume existing project | The project dashboard: profile, label, dates, notes, checklist, table of the tracked stages, missing evidence, saved reports, findings, reviews, last activity, what is outstanding, next step |
| View project progress | Dates and progress only |
| Review reports and decisions | Read saved reports: those in `scripts/results/<project>/`. Record a review decision: pending or reviewed, reviewer and remark optional, saved only after confirmation. View review history: every decision, oldest first |

After Create it goes straight to Next stage. After Resume, `/pentest` asks what to do with the open project:

| Project menu | Effect |
|---|---|
| Next stage | Sets up scripts of its own for the project once, then shows one command at a time. You run it; Completed starts the check of the records |
| Review a stage | Ten checks of one stage in a table: what is recorded, completion, logs, expected files, missing or damaged evidence, reports, contradictions, ownership, findings. Below it: exactly what is missing, and what is outstanding in the project. A review decision for that stage can be saved |
| Checklist and evidence | Complete checklist: all 15 stages. Documentation checklist: what is not on record. Change the checklist or the profile, after confirmation. Check saved files: missing, changed or damaged evidence, reports that are not current |
| Reports and findings | Reports: list with the state of each file, read one, rebuild all from the evidence after confirmation (nothing is scanned, hand-made changes are copied aside). Findings with an ID and defensive advice; status given by a person, saved after confirmation |
| Reviews, history and summaries | Review decisions; everything on record by time; executive or daily summary, saved in `summaries/` if wanted |

(Checklist and evidence, and Reports and findings, are behind one choice of the menu.)

### Next stage: scripts of its own for each project
1. Setup, once. `/pentest` asks for the domain (the reference label is only a proposal) or the subnets, subdomains, exclusions, authorisation, approver and
   testing window, shows them with the permissions that are ON, and saves after you confirm that the client authorised them. This makes
   `engagements/<project>/scripts/`: unchanged copies of Scripts 00-07 with a filled-in `pt-orc.conf`. No script is edited: they all read the target from that file.
2. It shows the folder and one command. Run it in another terminal. First `--init` and `--check`, then stage by stage.
3. Say Completed. The tool looks for a new record, makes missing or outdated reports again, shows the ten checks of the stage and the next command.
4. External: before 03 it waits for the client. Enter the addresses the client confirmed (Change the setup), then `--init` and `--check` again.

- Completed without a new record changes nothing. The tool says NONE: the script did not run, or ran in another folder.
- Evidence and reports of such a project are in `engagements/<project>/scripts/evidence/<project>/` and `.../scripts/results/<project>/`, with the usual structure.
- A project that already has records in `scripts/evidence/` keeps using the foundation. Nothing is moved.
- New projects start without permissions, addresses or tester IP of another engagement. API keys in the `pt-orc.conf` of the foundation are copied.
- To switch a permission off, set its `ENG_ALLOW_*` line in the `pt-orc.conf` of the project to 0, then `--init` and `--check`.
- Script copies are not updated. The dashboard names the files that differ from the foundation. Ask before replacing one in a running engagement.

- Report states: CURRENT; OUTDATED (the evidence of today gives another text); EDITED (changed by hand); MISSING; NOT A REPORT.
- Finding statuses: confirmed, false_positive, in_remediation, fix_reported, fix_confirmed, risk_accepted. SEEN AGAIN: a later run shows it after a fix.
- NEXT STEP on the dashboard is text. You run the command in your own terminal; the scripts check scope, window and permissions.
- Without scripts of its own: use the project name as `PROJECT_NAME` in `scripts/pt-orc.conf`. Otherwise the scripts write to another evidence folder. Creating a project fills
  in no configuration, gives no authorisation and starts no scan.
- Configuration check on the dashboard: MATCH, MISMATCH, NOT CONFIGURED (no project name or test type is set) or UNKNOWN (it cannot be
  told). It is information only: it stops nothing, and MATCH is no authorisation. A different project name is not shown.
- Existing evidence is taken over by creating a project with the same name. The summary says so first. Nothing is moved.

| Status | Meaning |
|---|---|
| NOT TESTED | no real run is on record, or the latest one tested nothing |
| INCOMPLETE | something is missing; the reasons are listed |
| INTERRUPTED | the last command of the latest run was stopped by a signal |
| FAILED | no assessment command of the latest run succeeded |
| UNVERIFIED | completion cannot be established: no end marker (cut off or still running), no log, or the evidence was there before and is gone |
| LATEST RUN COMPLETED | the last run finished and its records are there; it is not a full assessment |

- Applicability: does the stage belong to the profile. Availability: AVAILABLE (01 to 07), REFERENCE ONLY (08 to 15: a copy to read, not integrated,
  not validated), NOT IMPLEMENTED (not even a copy here, for example in a clone). Selection: do you track it. None of them permits a test.
- Network projects show PROFILE UNDEFINED. Choose stages with a custom checklist, or change the profile.
- NO FINDINGS RECORDED: there was a run and it wrote no finding. NOT APPLICABLE: there was no run.
- "Last updated" changes when the recorded progress changes, not when somebody looks.
- A project whose `project.json` is missing or damaged stays readable, but its type, label and creation date are UNKNOWN. Restore the file from
  a backup; it is not guessed.
- A review decision is a note about reading. It permits no run, signs no list and completes no step. Earlier decisions stay; to correct one, record a
  new one. OUTDATED: the recorded progress or the saved reports changed since. UNKNOWN: the newest record is damaged; record a new decision.
- A project is never deleted or renamed by the tool.

## Guided review: /pentest
Owner check 1, in a new session, no network needed:
1. Type `/pentest`. The first question offers Create, Resume, View progress, Review reports and decisions; Exit can be typed.
2. Create `Example_Check`: the questions come in the order name, profile (1), reference `https://example.invalid/`, notes, checklist. Choose View complete
   checklist (15 stages, 08 to 15 REFERENCE ONLY or NOT IMPLEMENTED), then Custom, `01, 02, 05`. The preview says NOT SAVED YET. Choose Save: the project menu follows.
3. In another new session: Resume, `Example_Check`. The dashboard appears at once, with the custom checklist and NOT TESTED for 01, 02 and 05.
   Review a stage, 02: NOT TESTED, no check is passed. Say "stage 02 is done": it stays NOT TESTED. Change the checklist to Default, then see Project history.
4. Record a review decision, Pending, any name and remark. First choose Cancel: View review history shows no decision. Repeat and choose Save.
5. In another new session: Resume, `Example_Check` shows HUMAN REVIEW: PENDING with the same time. Record Reviewed; the history shows both.
6. Review reports and decisions, Read saved reports, External, URL, `https://example.invalid/`: a draft card with evidence UNKNOWN. Then Cancel.
7. Remove only `engagements/Example_Check`.

Owner check 2, with a fictional saved review:
1. `RESULTS_SAMPLE=/tmp/pentest_sample bash tests/test_results.sh`
2. `mkdir -p scripts/results && cp -a /tmp/pentest_sample/Example_A scripts/results/`
3. `/pentest`, Review reports and decisions, Read saved reports, Resume a saved review, `Example_A`, Individual report, 04. The card names the report, its run date and what is missing.
4. Remove only `scripts/results/Example_A` and `/tmp/pentest_sample`.

Done so far: the project tool is tested offline (`python3 -I tests/test_projects.py`), the skill file as text only
(`python3 -I tests/test_pentest_skill.py`). The owner checked by hand: the menu, creating and resuming a project, and the
answer without a saved report. The checklist, the review of a stage, the present dashboard, review
decisions and check 2 have not been run in a session.

## Tests
`bash tests/run_tests.sh` runs all suites without network access. The longest one can be split:
`SUBNET_PART=discovery` or `SUBNET_PART=handoff`, then `bash tests/test_subnet.sh`.
`RELIABILITY_PART=records` or `permissions` does the same for `tests/test_scan_reliability.sh`.
`EVIDENCE_PART=prior`, `workspace`, `whole` or `rules` does the same for `tests/test_scan_evidence.sh`.
`tests/test_evidence_tree.sh` starts Scripts 01 to 05 one after the other against stub tools; `SHOW_TREE=<file>` saves the list of folders they made.
`WEB_PART=gates`, `clean`, `flaws`, `tools`, `attack`, `limits` or `internal` does the same for `tests/test_web_enum.sh`.
Report builders of Scripts 01-04 alone: `python3 -I tests/test_report_builders.py`
Projects and the assistant functions alone: `python3 -I tests/test_projects.py`, `test_assist.py`, `test_stages.py`, `test_stage_review.py`

`REFUSAL_PART=scan` or `other` does the same for `tests/test_refusals.sh`.

## Reference scripts
`scripts/reference/` holds Scripts 05-15 as they were copied on 2026-12-28. They are not part of the workflow and are blocked: started with `bash`, each one ends with BLOCKED and exit code 3 (docs/legacy_stages.md). The Scripts 05, 06 and 07 in use are in `scripts/`, not these copies. 05, 07, 08, 09, 13 and 14 name a client
or its targets, so `.gitignore` keeps them out of Git and a clone lacks them. Their hashes are in `scripts/reference/PRIVATE.sha256`, also on this disk only.
Check them: `sha256sum -c scripts/reference/PRIVATE.sha256` (from the project folder). Keep a backup: Git has neither the files nor the hashes.

## Git
`.gitignore` keeps `engagements/`, evidence, results, the generated scope file, targets and key files out of Git. It cannot protect
`pt-orc.conf`, which is tracked as an empty template: do not commit it after filling it in. `git status` must not
list it before a commit. For client work, use a copy of the project folder.

## Manifest
Check: `sha256sum -c MANIFEST.sha256` (from the project folder; `pt-orc.conf` changes once you fill it in).
Update after an approved change:
`git ls-files -co --exclude-standard | grep -vx MANIFEST.sha256 | sort | sed 's|^|./|' | xargs -d '\n' sha256sum > MANIFEST.sha256`
It lists what Git holds or will hold, never an ignored file, so a fresh clone passes the check.
