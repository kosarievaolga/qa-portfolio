# Test Case Template

> Copy this template for every test case. One test case checks one clear thing.

---

## TC-001: [Verify that ... (what is being checked)]

| Field | Value |
|-------|-------|
| **Test Case ID** | TC-001 |
| **Project / Product** | |
| **Module / Feature** | |
| **Requirement ID** | REQ-001 |
| **Author** | Olha Kosarieva |
| **Date created** | YYYY-MM-DD |
| **Priority** | High / Medium / Low |
| **Type** | Positive / Negative / Boundary |
| **Test level** | Smoke / Regression / Functional |
| **Platform** | iOS / Android / Web |

### Preconditions

- (e.g. User has a registered account)

### Test data

| Field | Value |
|-------|-------|
| Email | test.user@example.com |
| Password | Test1234! |

### Steps and expected results

| Step | Action | Expected result |
|------|--------|-----------------|
| 1 | | |
| 2 | | |
| 3 | | |

### Postconditions

- (e.g. User is on the home screen)

### Execution result

| Field | Value |
|-------|-------|
| **Actual result** | |
| **Status** | Pass / Fail / Blocked / Not run |
| **Executed by / date** | |
| **Linked bug** | BUG-XXX |

---

## Example (filled in)

## TC-001: Verify successful login with valid credentials

| Field | Value |
|-------|-------|
| **Test Case ID** | TC-001 |
| **Module / Feature** | Authentication |
| **Requirement ID** | REQ-001 |
| **Priority** | High |
| **Type** | Positive |
| **Test level** | Smoke |

**Preconditions:** User has a registered account and is on the login screen.

**Test data:** Email `test.user@example.com`, Password `Test1234!`

| Step | Action | Expected result |
|------|--------|-----------------|
| 1 | Enter a valid email | Email is shown in the field |
| 2 | Enter a valid password | Password is masked |
| 3 | Tap "Log in" | User is redirected to the home screen, welcome message is displayed |

---

## Checklist for good test cases

- One test case = one purpose
- Steps are short and clear, anyone can repeat them
- Expected result is specific and verifiable
- Test data is written down, not "any valid email"
- Cover positive, negative and boundary scenarios
