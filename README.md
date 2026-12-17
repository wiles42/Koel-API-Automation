## Latest Jenkins Execution Results

**Date:** December 16, 2026  
**Branch:** `feature/add-new-api-tests`  
**Commit:** `2e7b933`  
**Build Status:** UNSTABLE

Both Postman collections were successfully executed through Jenkins using Newman. Authentication succeeded, all requests executed without request-level errors, and JUnit reports were successfully generated.

| Metric | Sprint 8 | Sprint 12 |
|---|---:|---:|
| Requests executed | 39 | 30 |
| Request execution errors | 0 | 0 |
| Test script execution errors | 0 | 0 |
| Pre-request script execution errors | 0 | 0 |
| Total assertions | 99 | 107 |
| Passed assertions | 86 | 44 |
| Failed assertions | 13 | 63 |
| Assertion pass rate | 86.9% | 41.1% |
| Execution duration | 4s | 3.9s |
| Average response time | 80ms | 103ms |

## Sprint 12 — Known API and Documentation Discrepancies

The remaining assertion failures primarily reflect differences between expected API behavior and actual responses observed in the QA environment.

| Scenario | Expected Result | Actual Result |
|---|---|---|
| Single Like/Unlike Song | Array containing interaction, song, and user data | Object containing song_id, liked, and play_count |
| Like Multiple Songs | Song, artist, album, and user data | Artist, album, and user data missing |
| Unlike Multiple Songs | 200 OK with JSON response | 204 No Content |
| Missing single song ID | 422 Unprocessable Entity | 500 Internal Server Error |
| Invalid single song ID | 404 Not Found | 500 Internal Server Error |
| Like Multiple Songs with invalid ID | 404 Not Found | 500 Internal Server Error |
| Unlike Multiple Songs with invalid ID | 404 Not Found | 204 No Content |
| Invalid authentication token | 401 Unauthorized | 302 Found |

### Sprint 12 Failure Breakdown

| Scenario | Failed Assertions |
|---|---:|
| Single Like/Unlike response structure | 12 |
| Batch Like response structure | 12 |
| Batch Unlike status and response structure | 28 |
| Missing song ID | 1 |
| Invalid song IDs and error responses | 6 |
| Invalid authentication tokens | 4 |
| **Total** | **63** |

Multiple assertions can fail because of a single underlying response discrepancy. The 63 failed assertions do not represent 63 independent defects.

The expected response assertions have been retained to preserve visibility into potential API defects and documentation inconsistencies.

The batch unlike endpoint's response contract requires clarification. Its actual state change has not been independently verified. Missing user data also prevents verification of Last.fm session key masking; this does not establish that sensitive data is exposed.

### Successfully Validated Behavior

- Successful authentication and token retrieval.
- Single-song like and unlike state transitions.
- Batch-like responses containing the requested song IDs.
- Rejection of unsupported HTTP methods.
- Batch validation for missing and empty song arrays.
- Redirect behavior for unauthenticated requests.
- Successful setup and cleanup response statuses.

### Remaining Limitations

Some negative-response assertions encounter HTML or empty responses instead of the expected JSON error body. API and documentation discrepancies require confirmation against the intended API contract.

Previously committed credentials have been removed from the current configuration and the password has been rotated. Historical Git credential exposure still requires coordinated remediation.