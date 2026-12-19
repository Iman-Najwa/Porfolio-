# TEST SUMMARY REPORT – SAMPLE LOGIN PAGE

## 1. Project Information

**Project Name:** Sample Login Page Testing  
**Prepared By:** Nur Iman Najwa Binti Zahri  
**Testing Type:** Functional Testing  
**Testing Method:** Manual Testing  
**Report Type:** Test Summary Report

## 2. Testing Overview

The purpose of this testing activity is to evaluate the functionality of a sample login page using positive and negative test scenarios.

The testing focuses on login authentication, input validation and system responses.

## 3. Testing Scope

The following areas are included:

- Login using valid credentials.
- Login using an invalid username.
- Login using an invalid password.
- Login with empty fields.
- Login with an empty username.
- Login with an empty password.

## 4. Test Execution Results

The following results are simulated for portfolio practice.

| Test Case ID | Test Scenario | Result |
|---|---|---|
| TC001 | Valid credentials | Pass |
| TC002 | Invalid username | Pass |
| TC003 | Invalid password | Pass |
| TC004 | Both fields empty | Fail |
| TC005 | Empty username | Fail |
| TC006 | Empty password | Pass |

### Execution Summary

| Description | Total |
|---|---:|
| Total Test Cases | 6 |
| Passed | 4 |
| Failed | 2 |
| Blocked | 0 |
| Not Executed | 0 |

**Pass Rate:** 66.67%

Pass Rate = (Passed Test Cases / Total Executed Test Cases) × 100

## 5. Defect Summary

| Bug ID | Description | Severity | Status |
|---|---|---|---|
| BUG001 | Login form accepts empty username | High | Open |
| BUG002 | Incorrect password does not display a clear error message | Medium | Open |

**Total Sample Defects:** 2

## 6. Testing Observations

Based on the simulated results:

- Valid login credentials are handled successfully.
- Invalid username and password scenarios are rejected.
- Input validation issues were identified in the empty-field scenarios.
- Defects were documented for further investigation and correction.

## 7. Recommendations

- Improve validation for required login fields.
- Ensure appropriate error messages are displayed.
- Retest reported defects after corrections.
- Perform regression testing after system changes.

## 8. Conclusion

The simulated testing exercise demonstrates how functional test cases can be executed, results recorded and defects documented.

The results highlight the importance of input validation and appropriate system responses. Further testing and retesting would be required to confirm that reported issues have been resolved.

## 9. Portfolio Disclaimer

This report contains simulated results prepared for learning and portfolio demonstration. The figures and findings do not represent testing performed on a real production application.
