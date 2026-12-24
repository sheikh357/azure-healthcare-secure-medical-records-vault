# Design and implementation

## Network

I separated the workstation, private endpoint and Bastion into three subnets. Bastion provided remote administration without a public IP on the VM. I disabled public storage access and approved a private endpoint for Blob Storage. A private DNS record lets the application keep the normal service hostname.

To check an equivalent lab from an authorized Windows workstation, substitute your account name and run these read-only checks.

~~~powershell
$storageHost = "<account>.blob.core.windows.net"
Resolve-DnsName $storageHost
Test-NetConnection $storageHost -Port 443
~~~

Compare the resolved address to the endpoint in Azure. Confirm TCP succeeds, then use an authorized identity to open a sample file. TCP success alone cannot establish authorization.

## Identity and encryption

I required secure transfer and TLS 1.2, disabled anonymous and shared-key access, and used Microsoft Entra authorization. I granted a dedicated user-assigned identity Key Vault Crypto Service Encryption User so Storage can use a customer-managed key. I enabled vault soft delete and purge protection.

The upload operator had Storage Blob Data Contributor at account scope. The application identity had Storage Blob Data Reader on each container. For production, limit that identity to approved records if drafts are restricted. Application code must enforce patient-level authorization.

## Recovery and cost

I enabled 14-day soft delete for blobs and containers and retained earlier versions. I placed finalized copies in a separate container with a one-day unlocked retention policy for testing. Agree retention periods with the records owner before locking a policy.

The lab rule targeted base block blobs after their last modification. Cool eligibility began after 30 days and Archive after 180. A deletion action after 2,555 days was a lab setting. The public example omits it. Earlier versions need separate management. Review retrieval fees and clinical wait times before moving records offline.

## Monitoring

I configured Defender for Storage with a monthly on-upload scanning cap of 10 GB and sent Blob diagnostics to Log Analytics. Verify the selected diagnostic categories, then run the query in the testing folder after interacting with a sample document. Keep identifying fields and raw logs private.
