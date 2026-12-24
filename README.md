# Protecting medical records in Azure

**Younas Sohail · Cloud infrastructure portfolio · Microsoft Azure**

In a fictional five-branch hospital, a ransomware incident made patient histories unavailable for three days. I built an 18-resource Azure pilot with sample files to explore three questions. Who can reach a report? Can an operator delete a finalized copy? How can staff recover an earlier version?

[Read the 10-page case study](docs/Case-study.pdf) · [Review the test results](testing/results.md) · [Explore the lab design](architecture/design.md) · [View the Azure screenshot gallery](screenshots/)

## Private access path

~~~mermaid
flowchart TD
  Admin[Administrator] --> Bastion[Azure Bastion] --> VM[Windows workstation]
  VM -->|Private DNS and HTTPS| PE[Blob private endpoint]
  PE --> Storage[Azure Blob Storage]
  Storage --> Working[Versioned working reports]
  Storage --> Final[Final reports under retention]
  Storage -. Managed identity .-> KV[Azure Key Vault]
  Storage -. Activity logs .-> LA[Log Analytics]
  VM -->|Outbound web traffic| NAT[NAT gateway]
~~~

## What I verified

- A private workstation could upload and retrieve a sample file. An external request failed with public access disabled.
- Azure rejected a delete during the one-day retention test. The policy remained unlocked for the exercise.
- I restored a previous version and recovered a deleted snapshot. Direct blob undelete remains a separate test.
- A tag lookup failed while the file download succeeded. The [audit query](testing/operations.kql) distinguishes the operations.

## Explore the project

This is a documented portal lab. The [tiering example](policies/tiering-example.json) is disabled, limited to a sample container and excludes automatic deletion. It demonstrates the structure of the rule. The [design notes](architecture/design.md) explain how the lab policy differed.

The project uses fictional records. I excluded private Azure screenshots, identifiers and raw logs. This pilot does not establish clinical readiness, ransomware recovery time or regulatory compliance.
