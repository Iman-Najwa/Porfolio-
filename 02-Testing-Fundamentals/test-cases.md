# TEST CASE DOCUMENT – SAMPLE LOGIN PAGE

## 1. Project Information

**Project Name:** Sample Login Page Testing  
**Prepared By:** Nur Iman Najwa Binti Zahri  
**Testing Type:** Functional Testing  
**Test Method:** Manual Testing

## 2. Test Objective

The objective is to verify that the login page works correctly with valid and invalid user inputs and displays appropriate system responses.

## 3. Test Data

For this example, use dummy test credentials:

- Valid Username: `testuser`
- Valid Password: `Test123!`
- Invalid Username: `wronguser`
- Invalid Password: `Wrong123!`

These are sample values only. They are not real account credentials.

## 4. Test Cases

### TC001 – Login with Valid Credentials

**Priority:** High  
**Test Type:** Positive Testing

**Precondition:** The login page is accessible.

**Test Steps:**
1. Open the sample login page.
2. Enter the valid username.
3. Enter the valid password.
4. Click the Login button.

**Expected Result:** The system should authenticate the user and display the appropriate successful login page.

**Actual Result:** To be recorded after execution.

**Status:** Not Executed

---

### TC002 – Login with Invalid Username

**Priority:** High  
**Test Type:** Negative Testing

**Precondition:** The login page is accessible.

**Test Steps:**
1. Open the sample login page.
2. Enter an invalid username.
3. Enter the valid password.
4. Click the Login button.

**Expected Result:** The system should reject the login attempt and display an appropriate error message.

**Actual Result:** To be recorded after execution.

**Status:** Not Executed

---

### TC003 – Login with Invalid Password

**Priority:** High  
**Test Type:** Negative Testing

**Precondition:** The login page is accessible.

**Test Steps:**
1. Open the sample login page.
2. Enter the valid username.
3. Enter an invalid password.
4. Click the Login button.

**Expected Result:** The system should reject the login attempt and display an appropriate error message.

**Actual Result:** To be recorded after execution.

**Status:** Not Executed

---

### TC004 – Login with Empty Fields

**Priority:** Medium  
**Test Type:** Negative Testing

**Precondition:** The login page is accessible.

**Test Steps:**
1. Open the sample login page.
2. Leave the username field empty.
3. Leave the password field empty.
4. Click the Login button.

**Expected Result:** The system should prevent submission and display required-field validation messages.

**Actual Result:** To be recorded after execution.

**Status:** Not Executed

---

### TC005 – Login with Empty Username

**Priority:** Medium  
**Test Type:** Negative Testing

**Precondition:** The login page is accessible.

**Test Steps:**
1. Open the sample login page.
2. Leave the username field empty.
3. Enter the valid password.
4. Click the Login button.

**Expected Result:** The system should prevent login and display a username validation message.

**Actual Result:** To be recorded after execution.

**Status:** Not Executed

---

### TC006 – Login with Empty Password

**Priority:** Medium  
**Test Type:** Negative Testing

**Precondition:** The login page is accessible.

**Test Steps:**
1. Open the sample login page.
2. Enter the valid username.
3. Leave the password field empty.
4. Click the Login button.

**Expected Result:** The system should prevent login and display a password validation message.

**Actual Result:** To be recorded after execution.

**Status:** Not Executed

## 5. Test Case Summary

| Test Case ID | Scenario | Priority | Status |
|---|---|---|---|
| TC001 | Valid credentials | High | Not Executed |
| TC002 | Invalid username | High | Not Executed |
| TC003 | Invalid password | High | Not Executed |
| TC004 | Both fields empty | Medium | Not Executed |
| TC005 | Empty username | Medium | Not Executed |
| TC006 | Empty password | Medium | Not Executed |

**Total Test Cases:** 6  
**Executed:** 0  
**Not Executed:** 6

## 6. Conclusion

These six test cases cover basic positive and negative login scenarios. They provide a foundation for checking authentication behaviour and input validation. Actual results will be updated after testing the sample application.
