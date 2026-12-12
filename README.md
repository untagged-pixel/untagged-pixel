# Benjamin Huffaker

Identity and access work. Active Directory, Entra ID, AWS IAM - governance, detection, and
the operational edges where access gets applied to the wrong thing.

PowerShell and Shell are the default because they are what the platforms speak. Python
appears where a library beats the shell equivalent: `ad-helpdesk-password-reset` uses
`ldap3` for correct `unicodePwd` encoding and tested filter escaping, with a PowerShell twin
for desks that won't install it.

## Work

| Repo | |
| --- | --- |
| `hybrid-identity-detection-lab` | Azure Arc onboarding, Sentinel ingestion, KQL detections for privileged-group and connector abuse |
| `entra-iam-governance-toolkit` | Read-only Conditional Access baselining and stale account audits |
| `ad-helpdesk-password-reset` | Confirmation-gated AD reset over LDAPS |
| `aws-identity-security-lab` | Study lab - least-privilege IAM design and CloudTrail role-assumption forensics |
| `cloud-security-labs` | Study notes - IAM policy design, GuardDuty, Config compliance, SCPs |
| `windows-dfir-triage-toolkit` | Endpoint triage collection with escalation-ready artifact bundles |
| `windows-workstation-baseline` | Hardening baseline with Apply/Status/Rollback and a written threat model |
| `portable-fedora-environment` | Encrypted, hardware-independent Fedora environment with mirror backups |

## Conventions

Labs are labelled as labs. Credentials, hostnames, and tenant identifiers are placeholders
or redacted. Sanitized samples ship in `samples/` or `evidence/`. Delegated rights and Graph
scopes are stated least-privilege, in the README, before the usage section.
