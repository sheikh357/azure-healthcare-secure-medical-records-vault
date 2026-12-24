# Evidence and troubleshooting

These are summarized lab observations. Use disposable samples in an isolated environment for repeat tests.

| Check | Observation | Remaining check |
|---|---|---|
| External access | External listing returned HTTP 403. Public access was disabled. | Repeat with the same identity and same object on both paths. |
| Private connection | Private DNS resolved the endpoint and TCP 443 succeeded. Upload returned 201 and download returned 200. | Validate each branch and its downtime procedure. |
| Encryption | Azure displayed the customer-managed key and a user-assigned identity. | Rehearse key recovery in a separate lab. |
| Retention | Azure explicitly rejected deletion of a protected final PDF. | Confirm the approved period and test overwrite protection. |
| Recovery | The current report returned from 46.9 to 46.47 KiB. A deleted snapshot reappeared. | Test direct undelete, compare recovered bytes and measure elapsed time. |
| Lifecycle | The portal showed the enabled rule and both tiering thresholds. | Observe actual transitions and measure archive retrieval. |
| Application role | Reader assignments appeared on both containers. | Use the application identity to verify reads succeed and writes fail. |

## Three issues I investigated

**Portal access.** The private storage connection worked even when a portal connection failed. I tested the two destinations separately. After configuring NAT, the observed outbound address matched the gateway and storage still resolved privately. An earlier portal test also succeeded, so NAT alone cannot explain the original failure.

**Defender setup.** The upload scanning configuration reported an unregistered Microsoft.EventGrid provider. I registered it and saved the settings again. A separate on-demand scan completed in 15 seconds with six objects scanned and no threats, skips or failures. That scan does not prove coverage of future uploads.

**Tag access.** GetBlobTags returned 403 followed by GetBlob returning 200. I would check whether the application needs tags before expanding its permissions. OAuth alone does not identify which principal performed a request.
