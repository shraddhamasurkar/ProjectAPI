# AI-Assisted Test Case Generation — HubSpot CRM Batch Associations API

## Overview
This document describes the automated test suite generated using **Postman AI Agent Mode**
for the HubSpot CRM v3 Batch Associations endpoint. The tests were generated, reviewed,
and validated as part of the API quality enhancement initiative.

---

## Endpoint Under Test

| Property        | Value                                                                 |
|-----------------|-----------------------------------------------------------------------|
| **Method**      | `POST`                                                                |
| **URL**         | `{{baseUrl}}/crm/v3/associations/:fromObjectType/:toObjectType/batch/create` |
| **Path Params** | `fromObjectType` (e.g. `contacts`), `toObjectType` (e.g. `companies`) |
| **Headers**     | `Content-Type: application/json`, `Accept: application/json`          |
| **Auth**        | Bearer token via `Authorization` header                               |

### Sample Request Body
```json
{
  "inputs": [
    {
      "from": { "id": "123" },
      "to":   { "id": "456" },
      "type": "contact_to_company"
    }
  ]
}
```

---

## Test Cases

### Basic Validation

| ID     | Test Name                  | Expected Outcome                                      |
|--------|----------------------------|-------------------------------------------------------|
| TC-01  | Valid status code           | Status is one of: 200, 201, 207, 400, 401, 403, 404, 429, 500 |
| TC-02  | Response time               | Response time < 5000ms                                |
| TC-03  | Content-Type header         | Response includes `application/json`                  |
| TC-14  | Valid JSON body             | Response body parses without errors                   |

### Success Scenarios (200 / 201)

| ID     | Test Name                        | Expected Outcome                                                  |
|--------|----------------------------------|-------------------------------------------------------------------|
| TC-04  | Full success response structure  | `status: "COMPLETE"`, `results[]`, `startedAt`, `completedAt` present; each result has `from.id`, `to.id`, `type` |
| TC-11  | Results count matches inputs     | `results.length === inputs.length`                                |
| TC-12  | No duplicate associations        | No two results share the same `from.id + to.id + type`            |
| TC-13  | Timestamp ordering               | `completedAt >= startedAt`                                        |

### Partial Success (207 Multi-Status)

| ID     | Test Name               | Expected Outcome                                                    |
|--------|-------------------------|---------------------------------------------------------------------|
| TC-05  | Multi-status structure  | `results[]` and `errors[]` both present; each error has `status` and `message` |

### Error Scenarios

| ID     | Test Name                    | Trigger Condition                          | Expected Outcome                                              |
|--------|------------------------------|--------------------------------------------|---------------------------------------------------------------|
| TC-06  | Generic error structure      | Any 4xx or 5xx                             | `status`, `message`, `correlationId` all present             |
| TC-07  | 400 Bad Request              | Missing/malformed `inputs`                 | Non-empty `message` and `category`                           |
| TC-08  | 401 Unauthorized             | Missing or expired token                   | `category` contains `AUTH` or `EXPIRED_AUTHENTICATION`       |
| TC-09  | 404 Not Found                | Invalid `fromObjectType` or `toObjectType` | Non-empty `message`                                          |
| TC-10  | 429 Rate Limit               | Too many requests                          | `Retry-After` header present OR message contains "rate"      |
| TC-15  | 500 Internal Server Error    | Server-side failure                        | Non-empty `message` and `category`                           |

---

## How to Run

### In Postman (manual)
1. Open the **CRM API Collections** collection.
2. Navigate to **Batch → Create multiple associations...** request.
3. Set path variables: `fromObjectType = contacts`, `toObjectType = companies`.
4. Add a valid Bearer token to the `Authorization` header.
5. Send the request — test results appear in the **Test Results** tab.

### Via Postman CLI (CI/CD)
```bash
# Install
npm install -g @postman/cli

# Authenticate
postman login --with-api-key YOUR_POSTMAN_API_KEY

# Run the collection (Batch folder only)
postman collection run 31032551-0cc63d9d-ea24-463c-a63e-40ba149214c2 \
  --folder "Batch" \
  --env-var "baseUrl=https://api.hubapi.com" \
  --reporters cli,json \
  --reporter-json-export results/batch-associations.json
```

### GitHub Actions Integration
```yaml
# .github/workflows/api-tests.yml
name: HubSpot CRM API Tests

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  api-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Install Postman CLI
        run: npm install -g @postman/cli

      - name: Authenticate
        run: postman login --with-api-key ${{ secrets.POSTMAN_API_KEY }}

      - name: Run Batch Associations Tests
        run: |
          postman collection run 31032551-0cc63d9d-ea24-463c-a63e-40ba149214c2 \
            --folder "Batch" \
            --env-var "baseUrl=https://api.hubapi.com" \
            --env-var "accessToken=${{ secrets.HUBSPOT_ACCESS_TOKEN }}" \
            --reporters cli,junit \
            --reporter-junit-export results/test-results.xml

      - name: Publish Test Results
        uses: mikepenz/action-junit-report@v3
        if: always()
        with:
          report_paths: results/test-results.xml
```

---

## AI Tool Used
These test cases were generated using **Postman Agent Mode** — an AI assistant built into
Postman that can analyze API endpoints, understand request/response schemas, and generate
comprehensive test suites covering happy paths, edge cases, and error conditions.

**Postman Collection:** [CRM API Collections](https://web.postman.co/workspace/My-Workspace~4ec1a9e1-e690-4fda-8ed5-5e8a30ab9db2/collection/31032551-0cc63d9d-ea24-463c-a63e-40ba149214c2)