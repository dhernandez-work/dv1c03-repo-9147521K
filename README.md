# dv1c03-repo-9147521K

Release pipeline proof of concept for the Carbon Calculation Web Application (CCWA),
RP-DV1C03 Coursework Final practice (POLITE ID 9147521K).

- `jenkinsfile-9147521K`: the declarative Jenkins pipeline (Jenkins "Script Path").
- Jenkins job `pipeline-9147521K` reads this file with *Pipeline script from SCM* and polls this repository every 3 minutes (`H/3 * * * *`).

## Release history

| Release | Change | Pipeline result |
| --- | --- | --- |
| 1 | `jenkinsfile-9147521K` added (PR #1) | Build #1 started by an SCM change, approved at STG4, SUCCESS |
| 2 | README release history (PR #2) | Detected by Poll SCM (`H/3 * * * *`) |
| 3 | Plain-English Jenkinsfile comments (PR #3) | Build #1 on the assignment VM, started by an SCM change, approved at STG4, SUCCESS |
| 4 | README release history for the VM run (PR #4) | Detected by Poll SCM on the assignment VM |
