# CareWell | Protecting medical records in Azure

**Azure blocked an attempt to delete a finalized report.** I also restored an earlier version of a working report and recovered a deleted snapshot. Those tests address two different risks in a hospital records system — losing a signed report and overwriting a draft.

I built this 18-resource Azure lab with fictional records. The scenario follows a five-branch hospital after ransomware disrupted access to patient histories for three days.

[Case study (10-page PDF)](docs/Case-study.pdf) · [Screenshot gallery](screenshots/) · [Test results](testing/results.md) · [LinkedIn walkthrough](https://www.linkedin.com/feed/update/urn:li:ugcPost:7541946242399080449/)

## What I tested

| Test | Result | Evidence |
| --- | --- | --- |
| Private access | Upload and download succeeded from the workstation. An external listing returned HTTP 403. | [Network settings](screenshots/01-networking/12.png) |
| Retention | Azure blocked deletion during a one-day test. The policy remained unlocked. | [Deletion error](screenshots/07-validation/30.png) |
| Recovery | I restored a previous blob version and recovered a snapshot. Direct blob undelete remains untested. | [Recovery notes](testing/results.md) |
| Malware scanning | Defender scanned six objects in 15 seconds with no threats, skips or failures. | [Scan results](screenshots/06-monitoring/49.png) |
| Audit logging | Reading tags returned 403 while downloading the same file returned 200. | [KQL query](testing/operations.kql) · [Operations](screenshots/06-monitoring/53.png) |

## Private access path

~~~mermaid
flowchart TD
  Admin[Administrator] --> Bastion[Azure Bastion] --> VM[Windows workstation]
  VM -->|Private DNS and HTTPS| PE[Blob private endpoint]
  PE --> Storage[Azure Blob Storage]
  Storage --> Working[Versioned working reports]
  Storage --> Final[Final reports under retention]
  Storage -. Managed identity .-> KV[Azure Key Vault]
  Storage -. Blob diagnostics .-> LA[Log Analytics]
  VM -->|Outbound web traffic| NAT[NAT gateway]
~~~

## Skills and technologies

- **Networking.** I used Azure Bastion for administration, Private Link and private DNS for storage, and a NAT gateway for outbound internet access.
- **Identity and encryption.** I configured Microsoft Entra ID, container-level Azure RBAC and a customer-managed key in Key Vault. I verified the reader assignments in the portal. Testing requests as the application identity is still pending.
- **Operations.** I used PowerShell to check connectivity and KQL in Log Analytics to distinguish a failed tag lookup from a successful download.

## Explore the project

This is a documented portal lab. The [tiering example](policies/tiering-example.json) is disabled, limited to a sample container and excludes automatic deletion. It demonstrates the structure of the rule. The [design notes](architecture/design.md) explain how the lab policy differed.

The project uses fictional records. I excluded private Azure screenshots, identifiers and raw logs. This pilot does not establish clinical readiness, ransomware recovery time or regulatory compliance.

## Acknowledgment

I completed this lab during PSEB cloud infrastructure training at PNY Trainings. Thank you to [Muhammad Arslan Akmal](https://www.linkedin.com/in/arslanakmal/) for your guidance.
