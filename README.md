## Latest Jenkins Execution Results

**Date:** December 17, 2026  
**Branch:** `feature/add-new-api-tests`  
**Commit:** `89dfdc5`  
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
| Execution duration | 4.1s | 4.1s |
| Average response time | 81ms | 109ms |

## Sprint 12 — Reviewer Feedback and Configuration Improvements

The following updates were made following the second round of code review:

- Replaced hardcoded base URLs in setup and cleanup scripts with the `baseURL` environment variable.
- Parameterized redirect location assertions using the `baseURL` environment variable.
- Updated song ID references to use collection variables.
- Restored non-sensitive collection variable values in the exported JSON due to Postman export limitations.
- Moved the collection-level `Accept: application/json` header configuration from the post-response script to the pre-request script.
- Removed remaining malformed manual authorization headers.
- Retained runtime authentication token generation and Jenkins credential management.

### Post-Correction Validation

Following these configuration improvements, both collections were rerun through Jenkins.

The Sprint 12 assertion pass rate remained unchanged. However, invalid single and batch like song ID requests now return a parseable error message of `Server Error` instead of the previously observed HTML responses.

The HTTP 500 responses persist, indicating potential backend error-handling defects rather than solely response-formatting issues.

Authentication redirects, missing response properties, and empty batch unlike responses also persist.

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
| Missing authentication token | 401 Unauthorized, pending contract confirmation | 302 Found |
| Invalid song ID error message | Requested song doesn't exist | Server Error for single and batch like requests |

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

The three no-token scenarios currently assert the observed HTTP 302 redirect behavior and therefore do not contribute to the failed assertion count.

The batch unlike endpoint's response contract requires clarification. Its actual state change has not been independently verified. Missing user data also prevents verification of Last.fm session key masking; this does not establish that sensitive data is exposed.

### Successfully Validated Behavior

- Successful authentication and token retrieval.
- Single-song like and unlike state transitions.
- Batch-like responses containing the requested song IDs.
- Correct liked status for songs returned by the batch-like endpoint.
- Rejection of unsupported HTTP methods.
- Batch validation for missing and empty song arrays.
- Redirect behavior for unauthenticated requests.
- Parameterized redirect location assertions.
- Successful setup and cleanup response statuses.
- Successful execution of both collections through Jenkins.
- Successful generation of JUnit test reports.

### Remaining Limitations

- HTTP 500 responses persist for missing and invalid song IDs after correcting the Accept header configuration.
- Authentication requests with missing or invalid tokens continue to return HTTP 302 instead of the expected HTTP 401.
- The outgoing Accept header has been configured in the collection-level pre-request script but has not been independently verified through request-level logging.
- Batch unlike responses contain no JSON body, preventing response structure validation.
- API and documentation discrepancies require confirmation against the intended API contract.
- Postman collection exports require manual restoration of non-sensitive song ID variable values under the current account configuration.

Previously committed credentials have been removed from the current configuration and the password has been rotated. Historical Git credential exposure still requires coordinated remediation.