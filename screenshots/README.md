# CareWell | Azure lab evidence

Selected portal excerpts from a simulated healthcare storage project. Identifying fields have been omitted.

## The workstation subnet has default outbound access disabled.

![The workstation subnet has default outbound access disabled.](01-networking/61.png)

## The storage account blocks public network access.

![The storage account blocks public network access.](01-networking/12.png)

## Key Vault has soft delete and purge protection enabled.

![Key Vault has soft delete and purge protection enabled.](02-encryption/4.png)

## Storage setup required secure transfer and TLS 1.2. Shared Key and anonymous access were deselected.

![Storage setup required secure transfer and TLS 1.2. Shared Key and anonymous access were deselected.](03-storage/9.png)

## A managed identity received Storage Blob Data Reader at container scope. This shows the assignment only.

![A managed identity received Storage Blob Data Reader at container scope. This shows the assignment only.](04-access-control/44.png)

## Setup selected 14 days of soft delete for blobs and containers, plus blob versioning.

![Setup selected 14 days of soft delete for blobs and containers, plus blob versioning.](05-data-protection/8.png)

## Defender scanned six objects and reported no threats, skips or failures.

![Defender scanned six objects and reported no threats, skips or failures.](06-monitoring/49.png)

## Log Analytics recorded OAuth operations including PutBlob and GetBlob.

![Log Analytics recorded OAuth operations including PutBlob and GetBlob.](06-monitoring/53.png)

## Azure rejected deletion of a sample report under an immutability policy.

![Azure rejected deletion of a sample report under an immutability policy.](07-validation/30.png)
