# Workflow and approvals

## Who decides what
```
pt-orc.conf --(00 --init)--> scope file, testing window, permissions   checked before any traffic
02 --discover        inventory, probes, UP / DOWN / UNREACHABLE / UNKNOWN, proposed_hosts.txt
      | a named person signs a copy
02 --check-approved  is the list acceptable? (nothing is written)
03 --plan            the same checks again, then batches of 5 or 10
03 --targets-file    one batch per command
03 --status          progress, read from the scans' own records
03 --tls-candidates  tls_proposed.txt
      | a named person signs a copy
04 --targets         checks the list, saves it as evidence, assesses it
05 --web-candidates  web_proposed.txt
      | a named person signs a copy
05 --targets         checks the list, saves it as evidence, tests it
06 --wp-candidates  wp_proposed.txt (only if 05 recognised WordPress)
      | a named person signs a copy
06 --targets         checks the list, saves it as evidence, reviews the sites
07 --service-candidates  service_proposed.txt
      | a named person signs a copy
07 --targets         checks the list, saves it as evidence, verifies the services
```
Sign copies, not the files inside `evidence/`: evidence stays as it was recorded.

## Approved list format
```
# engagement: <PROJECT_NAME>
# approved-by: <name>
192.0.2.10
```
A TLS or web list has the same headers and `ip:port` lines.

A list is refused if it is missing, empty, unsigned, for another engagement, or holds a range, a duplicate, an
excluded address or an address out of scope. A host list may hold only UP hosts; UNKNOWN hosts need their own list.

## DOWN evidence
```
# engagement: <PROJECT_NAME>
# approved-by: <name>
# assessment period: 2027-01-05T10:00:00+05:30 to 2027-01-05T11:00:00+05:30
# source-file: asset_register.txt
192.0.2.20,asset register,REG-17
```
It counts only while the newest probe record of the address lies inside the period.

## Interrupted work
- Discovery: `02 --discover --range <CIDR> --resume`. Saved replies are kept. ARP tools are not repeated.
- Batch: run the same batch file again. A completed batch is refused.
- A new plan replaces the old one and leaves out completed hosts.

## What a report calls a scan
`scripts_used.txt` has separate sections: actual executions, refused or declined attempts, offline
reclassification, planning and TLS proposals, dry runs. Only the first section sent traffic to targets.

A refused attempt has a record with its status, reason, command and time: `refused.txt` in the run folder, or
`evidence/<project>/refused/<step>_<time>.txt` when the script stopped before it had one. A step with only
refused attempts is reported as NOT TESTED. The last real run stays the latest run.
