## About

**All Test Cases Test Steps Video:** [Video (Youtube)](https://youtu.be/ot5YPeLCDfY) 

| Name  | Test Case Type | Test Step  |  Detail  |  Expected Result  | 
| ------------- |:-------------:|:-------------:|:-------------:|:-------------:|
| login_01      | Test Function (Positive)    | [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Login#test-case-login_01) <br> [Test Step: Video (Youtube)](https://youtu.be/ot5YPeLCDfY)    |Login with the correct email and the correct password.  | After clicking login, verify that 'Logged in as username' is visible   |
| login_02      | Test Function (Positive)    |  [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Login#test-case-login_02) <br> [Test Step: Video (Youtube)](https://youtu.be/ot5YPeLCDfY?t=47)   | Login with the correct email and the correct password then logout.  | After clicking login, verify that 'Logged in as username' is visible and after clicking logout, check logout successfully.  |
| login_03      | Test Function (Negative)    |   [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Login#test-case-login_03) <br> [Test Step: Video (Youtube)](https://youtu.be/ot5YPeLCDfY?t=87)  | Login with the correct email and the incorrect password.  |  Under the login form shows a message 'Your email or password is incorrect!' after clicking the login button.  |
| login_04      | Test Function (Negative)    |  [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Login#test-case-login_04) <br> [Test Step: Video (Youtube)](https://youtu.be/ot5YPeLCDfY?t=107)   | Login with the incorrect email and the correct password.  |  Under the login form shows a message 'Your email or password is incorrect!' after clicking the login button.  |
| login_05      | Test Function (Negative)    |  [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Login#test-case-login_05) <br> [Test Step: Video (Youtube)](https://youtu.be/ot5YPeLCDfY?t=127)   | Login with a filled-only email.  |  After click login, password input shows a message 'Please fill out this field.'  |
| login_06      | Test Function (Negative)    |  [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Login#test-case-login_06) <br> [Test Step: Video (Youtube)](https://youtu.be/ot5YPeLCDfY?t=146)   |  Login with a filled-only password. |  After click login, email input shows a message 'Please fill out this field.'  |
| login_07      | Test Function (Negative)    |  [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Login#test-case-login_07) <br> [Test Step: Video (Youtube)](https://youtu.be/ot5YPeLCDfY?t=163)   |  Login with the incorect format of email address. |  After click login, email input shows a message 'Please include an '@' in the email address..'  |

## How To Run Test

#### 1. Open spec file `e2eTest_login.cy.js` in folder `cypress/e2e/scripts/test_filledForm` Set test case in e2eTestCaseArray based on test cases: login to loop test all test cases that set in array and save changes.
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/dd8a5a2d-8f23-4ec4-819b-db2a3b9a7fcf" alt="how-to-run-1" width="800"/>

#### 2. Run command 
<details>
<summary><b>Open Cypress: </b>by 'npx cypress open'. E2E Tesing >> Choose a browser as 'Chrome' >> Select '2e2/scripts/test_filledForm' spec 'e2eTest_login.cy.js' to run spec >> Waiting for test results.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/1f7d3d8c-daa8-4e0c-ad63-438b5570938c" alt="how-to-run-2-1" width="800"/>
</details>

<details>
<summary><b>Run test from command: </b>by 'npm run login' which set as scripts in file 'package.json' to run test from spec file `e2eTest_login.cy.js` >> Waiting for test results with video recording.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/9fecbea7-4343-4e76-be96-b70d67a3f6af" alt="how-to-run-2-2" width="800"/>
</details>


## How To Set Test Case Criteria

After running the spec, the script from file `test_registerAndLogin.js` in folder `cypress/support/test_scripts` will get the criteria value from the sheet with the same name as the test case name that is set in `e2eTestCaseArray` in the Excel file name: `testCaseCriteria_login.xlsx` in the folder: `cypress/fixtures/testCaseCriteria` and convert the criteria value as an object array to control actions of filled form 'Login' and check the result is 'success' or 'failed'.

<details>
<summary><b>Scripts: </b>Get test case criteria value from Excel to test filled form 'Login' base on login|result </summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/3a888471-7f1a-46f7-ae4c-083eda062b91" alt="criterial-1" width="800"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/9aaea9f3-76e2-42b2-90c2-4a1e84cf8e76" alt="criterial-2" width="800"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/58b44e3f-8ac4-40e2-8dde-f1999ae210c8" alt="criterial-3" width="800"/>
</details>

***

### Test Cases Array: Criteria Keys & Sample Values 

* **type:** Test case type which is 'login'
* **testCaseName:** Test case name starts with 'login_' (e.g. 'login_01')

**e.g.** e2eTestCaseArray = [{ type: 'login',    testCaseName: 'login_01' }]

***

### Test Cases Criteria: Criteria Keys & Sample Values 
* **action: (Required)** Action to do in 'Signup / Login' page (e.g. 'login')
  * **login:** Login only.
  * **logout:**  Login and logout after login.
* **login|email:** Email for login.  (e.g. 'automated.test@mail.com')
* **login|password:** Password for login. (e.g. 'AutomatedTest')
* **login|name:** Username to check after login. (e.g. 'Automated Test')
* **login|result: (Required)** Result of this login test case. (e.g. 'success')
  * **success:** Result of login has to 'success'. (Note: If set action as 'logout' login|result has to set as 'success')
  * **failed-incorrect:** Result of login has to 'failed' with shows message the incorrect email or password after clicking the login button.
  * **failed-filledPassword:**  Result of login has to 'failed' with password input shows 'Please fill out this field.' after clicking the login button.
  * **failed-filledEmail:**  Result of login has to 'failed' with email input shows 'Please fill out this field.' after clicking the login button.
  * **failed-formatEmail:**  Result of login has to 'failed' with email input shows 'Please include an '@' in the email address..' after clicking the login button.

## Test Case: login_01

**Test Case:** login_01

**Test Case Type:** Test Function (Positive) 

**Test Case Detail:**  Login with the correct email and the correct password.

**Expected Result:** After click login, verify that 'Logged in as username' is visible

<details>
<summary><b>Test Case Criteria</b></summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/6208f14a-42f0-424a-9bb4-fa71fdf71c72" alt="login_01-test-case" width="1000"/>
</details>

**Test Step Video:** [Youtube](https://youtu.be/ot5YPeLCDfY)

**Test Step Image:**

<details>
<summary><b>1. Login:</b> Visit 'Signup/Login' page. Login with the correct email and the correct password.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/88264a5b-b72b-41e1-9c3b-33ea0cd5da10" alt="login_01-01" width="1000"/>
</details>

<details>
<summary><b>2. Home:</b> Check login success with username shows in menu header.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/391ec6f8-dfd2-4264-8f50-cbf5a29d61ae" alt="login_01-02" width="1000"/>

</details>

## Test Case: login_02

**Test Case:** login_02

**Test Case Type:** Test Function (Positive) 

**Test Case Detail:**  Login with the correct email and the correct password then logout.

**Expected Result:** After clicking login, verify that 'Logged in as username' is visible and after clicking logout, check logout successfully.

<details>
<summary><b>Test Case Criteria</b></summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/7daad3a2-845d-43b1-9344-04784cd69ab4" alt="login_02-test-case" width="1000"/>
</details>

**Test Step Video:** [Youtube](https://youtu.be/ot5YPeLCDfY?t=47)

**Test Step Image:**

<details>
<summary><b>1. Login:</b> Visit 'Signup/Login' page. Login with the correct email and the correct password.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/a1354fb8-1433-4d06-85bd-bba8d741460c" alt="login_02-01" width="1000"/>

</details>

<details>
<summary><b>2. Check:</b> Check login success with username shows in menu header.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/c01cb0ad-f819-4ed8-a00e-aebfc7d8efc3" alt="login_02-02" width="1000"/>
</details>


<details>
<summary><b>3. Logout:</b> Click ‘Logout’ in the menu header.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/381c43cb-433c-4ea8-8099-a4c2fa8448a6" alt="login_02-03" width="1000"/>
</details>

<details>
<summary><b>4. Check:</b> Check logout success.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/a4745638-5a6a-489f-bb46-c676b8956877" alt="login_02-04" width="1000"/>
</details>

## Test Case: login_03

**Test Case:** login_03

**Test Case Type:** Test Function (Negative) 

**Test Case Detail:**  Login with the correct email and the incorrect password.

**Expected Result:** Under the login form shows a message 'Your email or password is incorrect!'  after clicking the login button.

<details>
<summary><b>Test Case Criteria</b></summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/4a70e0ea-f0b9-4205-947f-f1bf1573e2d5" alt="login_03-test-case" width="1000"/>
</details>

**Test Step Video:** [Youtube](https://youtu.be/ot5YPeLCDfY?t=87)

**Test Step Image:**

<details>
<summary><b>1. Login:</b> Visit 'Signup/Login' page. Login with the correct email and the incorrect password.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/94b28be2-5313-48a4-a50b-79f0ce5389a9" alt="login_03-01" width="1000"/>
</details>

<details>
<summary><b>2. Check:</b> Under the login form shows a message 'Your email or password is incorrect!' after clicking the login button.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/4d384f49-14a1-4e24-bf9c-ad2039b55360" alt="login_03-02" width="1000"/>
</details>

## Test Case: login_04

**Test Case:** login_04

**Test Case Type:** Test Function (Negative) 

**Test Case Detail:**  Login with the incorrect email and the correct password.

**Expected Result:** Under the login form shows a message 'Your email or password is incorrect!' after clicking the login button.

<details>
<summary><b>Test Case Criteria</b></summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/dcdd3ea1-a7e9-42fd-8435-69025288cd5f" alt="login_04-test-case" width="1000"/>
</details>

**Test Step Video:** [Youtube](https://youtu.be/ot5YPeLCDfY?t=107)

**Test Step Image:**

<details>
<summary><b>1. Login:</b> Visit 'Signup/Login' page. Login with the incorrect email and the correct password.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/b8546891-d6ae-4b63-a9e6-4eb8fca76e5d" alt="login_04-01" width="1000"/>
</details>

<details>
<summary><b>2. Check:</b> Under the login form shows a message 'Your email or password is incorrect!'  after clicking the login button.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/8ea69313-47f5-42aa-b999-703e25105839" alt="login_04-02" width="1000"/>
</details>

## Test Case: login_05

**Test Case:** login_05

**Test Case Type:** Test Function (Negative) 

**Test Case Detail:**  Login with a filled-only email.

**Expected Result:** After click login, password input shows a message 'Please fill out this field.'

<details>
<summary><b>Test Case Criteria</b></summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/82a32522-1c7e-4887-bdfd-7ceb3214aa6d" alt="login_05-test-case" width="1000"/>
</details>

**Test Step Video:** [Youtube](https://youtu.be/ot5YPeLCDfY?t=127)

**Test Step Image:**

<details>
<summary><b>1. Login:</b> Visit 'Signup/Login' page. Login with a filled-only email.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/ddaad6d4-f3c5-4524-96d0-75bbaaa956a5" alt="login_05-01" width="1000"/>
</details>

<details>
<summary><b>2. Check:</b> Password input shows a message 'Please fill out this field.' after clicking the login button.</summary>
<b>Note:</b> Image(2nd pic) was captured from test step video. When captured image(1st pic) from step in cypress open can't see input validation message.
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/50681cfc-3998-443c-a70a-c0bf5c2bed7f" alt="login_05-02-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/f66bb030-69a3-4771-a300-ff7a803ac858" alt="login_05-02-02" width="1000"/>
</details>

## Test Case: login_06

**Test Case:** login_06

**Test Case Type:** Test Function (Negative) 

**Test Case Detail:**  Login with a filled-only password.

**Expected Result:** After click login, email input shows a message 'Please fill out this field.'

<details>
<summary><b>Test Case Criteria</b></summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/96eb6cb4-7d11-4b7d-af4f-624601d19d11" alt="login_06-test-case" width="1000"/>
</details>

**Test Step Video:** [Youtube](https://youtu.be/ot5YPeLCDfY?t=146)

**Test Step Image:**

<details>
<summary><b>1. Login:</b> Visit 'Signup/Login' page. Login with a filled-only password.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/0c205a36-bb3a-4c40-8817-0031a4b007c4" alt="login_06-01" width="1000"/>
</details>

<details>
<summary><b>2. Check:</b> Email input shows a message 'Please fill out this field.' after clicking the login button.</summary>
<b>Note:</b> Image(2nd pic) was captured from test step video. When captured image(1st pic) from step in cypress open can't see input validation message.
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/8cec02cf-ef5c-492b-ad3b-7399802ca0c5" alt="login_06-02-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/c44a08c3-84e1-4c0f-a75c-a31aebd9fab0" alt="login_06-02-02" width="1000"/>
</details>

## Test Case: login_07

**Test Case:** login_07

**Test Case Type:** Test Function (Negative) 

**Test Case Detail:**  Login with the incorect format of email address.

**Expected Result:** After click login, email input shows a message 'Please include an '@' in the email address..'

<details>
<summary><b>Test Case Criteria</b></summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/f736b0de-25f5-452f-a4ea-1d4c3d951857" alt="login_07-test-case" width="1000"/>
</details>

**Test Step Video:** [Youtube](https://youtu.be/ot5YPeLCDfY?t=163)

**Test Step Image:**

<details>
<summary><b>1. Login:</b> Visit 'Signup/Login' page. Login the incorect format of email address.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/d5adaa69-677d-4cb6-9fcf-b349798cde14" alt="login_07-01" width="1000"/>
</details>

<details>
<summary><b>2. Check:</b> Email input shows a message 'Please include an '@' in the email address..' after clicking the login button.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/2f893dd8-01aa-424e-94f0-8833e8d442b5" alt="login_07-02" width="1000"/>
</details>




