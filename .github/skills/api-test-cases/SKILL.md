---
name: api-test-cases
description: "Use when writing or reviewing API test cases, REST endpoint checks, request/response assertions, auth flows, edge cases, and test data for this project."
argument-hint: "endpoint, auth, payload, expected status"
user-invocable: true
---

# API Test Cases

## When to Use
- Writing or reviewing API test cases in the Excel format used by this project
- Capturing endpoint coverage, request data, and expected outcomes
- Adding positive, negative, validation, auth, and edge-case coverage
- Tracking execution status, actual response, and reviewer comments

## Workflow
1. Start with the API contract: module, scenario, test case, endpoint, method, URL/body values, and inputs.
2. Write one row per test case in the Excel template with scenario and test case numbering.
3. Define the expected response before execution so the success criteria are explicit.
4. After running the test, record the actual response, status, date, and comments.
5. Keep scenario grouping clear and keep each row independent for execution and review.

## Excel Template

Use these columns exactly:

| Column | Purpose |
|---|---|
| MODULE | Functional area or feature name |
| SCENARIO NO. | Sequential scenario number within module |
| SCENARIO TITLE | Business flow or behavior under test |
| TEST CASE NO. | Sequential test case number within scenario |
| TEST CASE TITLE | Precise test condition being validated |
| API CALLS | Endpoint name or API action |
| METHODS | HTTP method such as GET, POST, PUT, PATCH, DELETE |
| VALUES FOR URL/BODY | Path params, query params, or body payload values |
| INPUTS | Required request fields, headers, auth, or preconditions |
| EXPECTED RESPONSE | Status code, body shape, validation message, or side effect |
| ACTUAL RESPONSE | Result observed during execution |
| STATUS | Pass, Fail, Blocked, or Not Run |
| DATE | Test execution date |
| Comments | Notes, defects, mismatches, or follow-up items |

## Case Design Rules
- Keep one test case per row.
- Keep scenario titles business-focused and test case titles validation-focused.
- Use clear API call names that describe behavior, not implementation.
- Maintain numbering consistency: scenario numbers and test case numbers should be unique in their scope.
- Include both valid and invalid inputs where relevant.
- Cover auth failures, validation failures, empty payloads, and boundary values.
- Make expected response specific enough to compare with actual response.
- Use comments for deviations, bugs, or environment issues.

## Output Style
- Prefer concise, consistent names for modules, scenarios, and test cases.
- Group related rows by module, then by scenario.
- Use deterministic test data and avoid hidden dependencies.
- If the repository uses Playwright, keep API tests consistent with the existing test layout under `tests/`.

## If You Need to Add Assets
- Put reusable examples in `./references/`.
- Put scripts or generators in `./scripts/`.
- Keep supporting files one level below this `SKILL.md`.