# BUG REPORT DOCUMENT – SAMPLE LOGIN PAGE

## 1. Project Information

**Project Name:** Sample Login Page Testing  
**Prepared By:** Nur Iman Najwa Binti Zahri  
**Testing Type:** Functional Testing  
**Report Type:** Software Defect Report

## 2. Purpose

The purpose of this document is to demonstrate how software defects can be identified, recorded and communicated during functional testing.

## 3. Sample Bug Report

### BUG001 – Login Form Accepts Empty Username

**Bug ID:** BUG001

**Bug Title:** Login form accepts an empty username.

**Module:** Login Page

**Severity:** High

**Priority:** High

**Environment:**
- Operating System: Windows
- Browser: Google Chrome
- Testing Type: Manual Functional Testing

**Precondition:** The sample login page is accessible.

**Steps to Reproduce:**
1. Open the sample login page.
2. Leave the username field empty.
3. Enter a password.
4. Click the Login button.

**Expected Result:**

The system should prevent the login attempt and display a validation message indicating that the username is required.

**Actual Result:**

For this fictional example, assume the system proceeds with the login request without displaying the required username validation message.

**Status:** Open

**Evidence:** No actual screenshot. This is a fictional example for portfolio practice.

---

### BUG002 – Incorrect Password Does Not Display an Error Message

**Bug ID:** BUG002

**Bug Title:** No appropriate error message is displayed when an incorrect password is entered.

**Module:** Login Page

**Severity:** Medium

**Priority:** Medium

**Environment:**
- Operating System: Windows
- Browser: Google Chrome
- Testing Type: Manual Functional Testing

**Precondition:** The login page is accessible.

**Steps to Reproduce:**
1. Open the sample login page.
2. Enter a valid username.
3. Enter an incorrect password.
4. Click the Login button.

**Expected Result:**

The system should reject the login attempt and display an appropriate error message.

**Actual Result:**

For this fictional example, assume the system rejects the login attempt but does not display a clear error message.

**Status:** Open

**Evidence:** No actual screenshot. This is a fictional example for portfolio practice.

## 4. Bug Report Information

| Field | Description |
|---|---|
| Bug ID | Unique defect reference |
| Bug Title | Short description of the issue |
| Module | Application section affected |
| Severity | Impact of the defect |
| Priority | Urgency of fixing the defect |
| Environment | Browser and operating system |
| Steps to Reproduce | Actions needed to recreate the issue |
| Expected Result | Correct system behaviour |
| Actual Result | Observed system behaviour |
| Status | Current defect progress |

## 5. Conclusion

A clear bug report helps developers understand and reproduce software defects. Proper documentation supports communication between testers and developers and helps improve overall software quality.

**Note:** BUG001 and BUG002 are fictional examples created for learning and portfolio demonstration. They have not been verified against a real application.
