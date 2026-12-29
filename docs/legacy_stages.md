# Legacy stages 08 to 15

These stages are **not implemented, not validated and blocked**. `scripts/reference/` keeps the scripts of an earlier project unchanged, for reading only.
None of their results may be used or reported. Do the work by hand and document it, or leave the stage NOT TESTED.

## How they are blocked
| Barrier | Effect |
|---|---|
| `scripts/reference/pt-orc.conf` | Every copy reads this file first. It prints BLOCKED and ends the script with exit code 3, also when it is started with `bash <file>` |
| No execute permission, read-only | A copy cannot be started by its name |
| Script 00, guided mode, `/pentest` | None of them starts a copy or prints a command for one. `/pentest` shows REFERENCE ONLY or NOT IMPLEMENTED |
| Project folders | `engagements/<project>/scripts/` never gets a copy |

Do not copy one of these files to another folder and do not remove the blocking file: outside this folder nothing stops them.
The copies of 05, 06 and 07 in the folder are blocked as well; the scripts in use are `scripts/05_web_enum.sh`, `06_wpscan.sh` and `07_service_verify.sh`.

## Why: main limitations found by the audit of 2026-12-29
| Stage | Unsafe | Wrong or missing results |
|---|---|---|
| 08 Application and API review | Targets of an earlier client are written into it; changing requests (PUT, DELETE, PATCH), logins and default passwords; its dry run opens connections | HTTP 500 counts as critical SQL injection, a site that answers 200 to everything gets critical findings; tests 13 to 21 never run |
| 09 AI and LLM review | Targets of an earlier client; about 135 paid model calls per target without a cost limit; can trigger real actions of an agent; writes the API key to the log | A plain web page gets 23 critical findings; without a key no endpoint is tested, and that is not said |
| 10 Cloud review | Guesses bucket names that can belong to strangers; follows redirects out of scope; attack strings without permission | Not a configuration review; an unreachable host gets findings; ordinary words match critical patterns |
| 11 Active Directory | No check of scope or testing window; attempts DCSync in its standard profile; the password spray ignores the lockout limit; passwords in command lines and logs | Any DCSync error is reported as "correct"; an unreachable controller ends as "complete" |
| 12 Report pack | Puts the configuration with keys and passwords into the text for an AI service and sends evidence out by default | A failed report still ends as "complete"; the reports of this project come from `orc_results.py` |
| 13 Active fuzzing | Targets of an earlier client; a typing error in the profile starts all ten attack tools; submits every form; contacts outside callback servers | commix always gives a critical finding; every nuclei hit is lost |
| 14 Vulnerability corpus | Targets of an earlier client; sends product names to outside services without permission; nuclei can contact callback servers | Versions are dropped, so unrelated CVEs become high findings; an unreachable service looks like a clean result |
| 15 Attack path synthesis | Sends the client's findings to an AI service if a key exists | Can invent steps; reads log lines as findings |

A stage leaves this list only after it was written anew for this project, with the scope and permission gate, the evidence layout and tests of its own, and after approval.
