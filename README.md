# Koel API Automation Testing

API test automation project for the [Koel](https://koel.dev/) music streaming application, built with **Postman**, **JavaScript assertions**, **Newman**, and **Jenkins**.

The project contains two automated API test collections covering song information, play-count interactions, recently played songs, and like/unlike song functionality, including positive, negative, boundary, and authorization scenarios.

## Tech Stack

- **Postman** — API requests, environments, and automated assertions
- **JavaScript** — response validation, reusable test data, and test setup and teardown
- **Newman** — command-line execution of Postman collections
- **Jenkins** — CI pipeline and secure credential management
- **Node.js / npm** — Newman installation and runtime
- **JUnit XML** — automated test result reporting
- **Git / GitHub** — source control and project hosting

## Test Coverage

### Original Koel API Collection

| Area | Examples of scenarios |
| --- | --- |
| Authentication | Obtain authorization and validate the returned token |
| Song information | Retrieve song metadata, invalid song IDs, missing IDs, unsupported HTTP methods, missing/invalid tokens |
| Play count | Verify increments across plays, response fields, missing/nonexistent song IDs, unsupported methods, missing/invalid tokens |
| Recently played songs | Verify list structure and IDs, counts of 0, 1, 5, and 100, invalid counts, unsupported methods, missing/invalid tokens |

### Sprint 12 — Like and Unlike Songs

| Area | Examples of scenarios |
| --- | --- |
| Like Song | Verify liked status, song ID, play count, and documented response structure |
| Unlike Song | Verify unliked status, song ID, play count, and documented response structure |
| Like Multiple Songs | Verify returned song IDs, response structure, song count, and liked status |
| Unlike Multiple Songs | Validate batch unlike behavior against documented requirements |
| Negative Testing | Invalid song IDs, missing required fields, empty arrays, and unsupported HTTP methods |
| Authorization | Missing and invalid bearer tokens |
| Security Validation | Verify sensitive user preferences are hidden in documented response structures |

## Test Design and Maintainability

The collections incorporate the following automation practices:

- Collection variables for reusable song IDs and authentication tokens.
- Environment variables for the base URL and authentication credentials.
- Collection-level authorization inheritance.
- Collection-level `Accept: application/json` header configuration.
- Pre-request scripts to establish known starting states.
- Post-response cleanup scripts to restore test data.
- Independent negative tests that isolate one invalid condition per request.
- JSON parsing within response validation tests to prevent unexpected response formats from interrupting unrelated assertions.
- Validation of returned song IDs against requested song IDs.
- Transparent reporting of discrepancies between documented and actual API behavior.

Setup and teardown scripts reduce dependencies on existing song interaction states and improve test repeatability.

## Repository Structure

```text
Koel-API-Automation/
├── collections/
│   ├── Koel-API.postman_collection.json
│   └── Sprint12-Like-Unlike-Songs.postman_collection.json
├── environments/
│   └── QA.postman_environment.json
├── .gitignore
├── Jenkinsfile
└── README.md
```

## Environment Configuration

Both collections use the shared QA environment.

| Variable | Purpose |
| --- | --- |
| `baseURL` | QA application URL |
| `email` | Authentication email |
| `password` | Authentication password |

The QA base URL is `https://qa.koel.app`.

Authentication credentials are supplied locally through Postman or at runtime through Jenkins. Real credentials must not be committed to the repository.

### Collection Variables

| Variable | Purpose |
| --- | --- |
| `authToken` | Authentication token generated at runtime |
| `songId1` | Valid song ID |
| `songId2` | Valid song ID |
| `songId3` | Valid song ID |
| `songId4` | Valid song ID |
| `invalidSongId` | Invalid song ID for negative testing |

Song ID variables are maintained within the Sprint 12 collection to reduce duplicated test data.

## Run the Tests Locally

**Prerequisites:** Node.js, npm, Newman, and valid Koel QA credentials.

Install Newman:

```bash
npm install -g newman
```

Provide your credentials through local shell environment variables named `KOEL_EMAIL` and `KOEL_PASSWORD`.

### Original API Collection

```bash
newman run collections/Koel-API.postman_collection.json \
  -e environments/QA.postman_environment.json \
  --env-var "email=$KOEL_EMAIL" \
  --env-var "password=$KOEL_PASSWORD" \
  --ignore-redirects \
  -r cli,junit \
  --reporter-junit-export newman-original-results.xml
```

### Sprint 12 Collection

```bash
newman run collections/Sprint12-Like-Unlike-Songs.postman_collection.json \
  -e environments/QA.postman_environment.json \
  --env-var "email=$KOEL_EMAIL" \
  --env-var "password=$KOEL_PASSWORD" \
  --ignore-redirects \
  -r cli,junit \
  --reporter-junit-export newman-sprint12-results.xml
```

The `--ignore-redirects` option preserves original HTTP redirect status codes for accurate response validation.

Credentials must not be hardcoded in collections, environment files, or pipeline scripts. Run commands containing credentials only on trusted machines.

## Jenkins CI Pipeline

The repository includes a declarative `Jenkinsfile` that:

1. Checks out the repository from GitHub.
2. Uses a Node.js installation configured in Jenkins as `NodeJS`.
3. Installs Newman using npm.
4. Retrieves authentication credentials from Jenkins Credentials.
5. Executes the original API collection.
6. Executes the Sprint 12 collection independently.
7. Publishes separate JUnit XML reports for both collections, even when assertions fail.

The pipeline uses `catchError` to allow subsequent test stages to execute when a collection returns failing assertions.

### Jenkins Configuration

- Install the NodeJS, Credentials, Credentials Binding, and JUnit plugins.
- Configure a Node.js tool installation named `NodeJS`.
- Create a Username with password credential with the ID `koel-credentials`.
- Configure a Pipeline job using **Pipeline script from SCM**.
- Select Git and enter the repository URL.
- Select the branch containing the updated Jenkinsfile.
- Set the script path to `Jenkinsfile`.

Authentication credentials are injected into Newman at runtime using Jenkins credential binding.

## Latest Execution

Final Jenkins regression execution following Sprint 12 reviewer feedback is pending.

Execution metrics for both collections will be recorded after the updated pipeline has been validated.

### Previously Observed Execution — October 13, 2026

| Metric | Original Collection |
| --- | ---: |
| Requests executed | 39 |
| Request execution failures | 0 |
| Assertions | 99 |
| Assertions passed | 83 |
| Assertions failed | 16 |
| Collection runtime | 3.9 seconds |

These results represent the previous pipeline execution and do not reflect the updated Sprint 12 collection.

## Known API Discrepancies

The following discrepancies have been observed during API testing.

| Scenario | Expected | Actual |
| --- | --- | --- |
| Missing authorization token | 401 Unauthorized | 302 Found in tested Sprint 12 scenarios |
| Invalid authorization token | 401 Unauthorized | 302 Found |
| Single song interaction with missing song ID | 422 Unprocessable Entity | 500 Internal Server Error |
| Batch like with nonexistent song ID | 404 Not Found | 500 Internal Server Error |
| Single song interaction response | Documented array with song and user data | Object containing song_id, liked, and play_count |
| Batch like response | Documented song, artist, album, and user data | Response missing some documented nested fields |
| Batch unlike response | 200 OK with documented response body | 204 No Content |

Authentication redirects persisted in verified requests despite the presence of the `Accept: application/json` header and disabled automatic redirects.

These observations represent potential API defects or documentation mismatches requiring confirmation against the API contract.

Assertions based on documented requirements are retained where appropriate rather than modified solely to force passing test results.

## Repository Maintenance and Security

- macOS system files are excluded through `.gitignore`.
- IntelliJ project configuration files are excluded.
- Node.js dependencies and generated Newman reports are excluded.
- Authentication credentials are managed outside source control.
- Authentication tokens are generated dynamically during execution.

## Project Focus

This project demonstrates practical experience with:

- API functional testing
- Positive, negative, and boundary testing
- Authentication and authorization testing
- Response structure and data validation
- Reusable test data management
- Deterministic test setup and teardown
- JavaScript assertions
- Secure CI credential management
- Jenkins pipeline integration
- Automated test result reporting
- API defect investigation and documentation

The project emphasizes maintainable, repeatable API automation and transparent reporting of actual API behavior rather than masking failures to achieve a successful build.