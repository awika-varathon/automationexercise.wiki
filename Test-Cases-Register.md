## Test Cases: About

**All Test Cases Test Steps Video:** [Video (Youtube)](https://youtu.be/yj741Sh6x14) 

| Name  | Test Case Type | Test Step  |  Detail  |  Expected Result  | 
| ------------- |:-------------:|:-------------:|:-------------:|:-------------:|
| reg_01      | Test Function (Positive)    |  [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Register#test-case-reg_01) <br> [Test Step: Video (Youtube)](https://youtu.be/yj741Sh6x14)   |  Signup with the unregistered email address and correct signup details then delete the new account after signup.    |  - After click 'Create Account button' button, create account succussfuly with verify that 'ACCOUNT CREATED!' is visible. <br> - After click ‘Delete Account’ button, delete account succussfuly with verify that 'ACCOUNT DELETED!' is visible.   |
| reg_02      | Test Function (Positive)    |  [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Register#test-case-reg_02) <br> [Test Step: Video (Youtube)](https://youtu.be/yj741Sh6x14?t=101)   |  Signup with already the registered email address.   |   Under the signup form shows a message 'Email Address already exist!'  after clicking the signup button.  |
| reg_03      | Test Function (Negative)    |  [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Register#test-case-reg_03) <br> [Test Step: Video (Youtube)](https://youtu.be/yj741Sh6x14?t=124)   |  Signup with the incorect format of email address.   |  After click signup button, email input shows a message 'Please include an '@' in the email address..'  |
| reg_04      | Test Function (Negative)    |  [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Register#test-case-reg_04) <br> [Test Step: Video (Youtube)](https://youtu.be/yj741Sh6x14?t=143)   |  Signup with a filled-only email.  |  After click 'Signup' button, name input shows a validation message 'Please fill out this field.'   |
| reg_05      | Test Function (Negative)    |  [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Register#test-case-reg_05) <br> [Test Step: Video (Youtube)](https://youtu.be/yj741Sh6x14?t=161)   |  Signup with a filled-only name.   |   After click 'Signup' button, email input shows a validation message 'Please fill out this field.'  |
| reg_06      | Test Function (Negative)    |   [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Register#test-case-reg_06) <br> [Test Step: Video (Youtube)](https://youtu.be/yj741Sh6x14?t=178)  |  Signup with the unregistered email address and an incorrect format Date of birth.   |   After clicking the button 'Create Account button', should not create an account successfully because the date of birth is wrong format.  |
| reg_07      | Test Function (Negative)    |   [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Register#test-case-reg_07) <br> [Test Step: Video (Youtube)](https://youtu.be/yj741Sh6x14?t=251)  |  Signup with the unregistered email address and correct account information with different name from signup form then delete the new account after signup.    |   - After click 'Create Account button' button, create account succussfuly with verify that 'ACCOUNT CREATED!' is visible. <br> - After click ‘Delete Account’ button, delete account succussfuly with verify that 'ACCOUNT DELETED!' is visible.  |

## How To Run Test

#### 1. Open spec file `e2eTest_register.cy.js` in folder `cypress/e2e/scripts/test_filledForm` Set test case in e2eTestCaseArray based on test cases: register to loop test all test cases that set in array and save changes.
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/fa2cf5e0-de2f-4e62-b5ac-7c7abf82fcce" alt="how-to-run-1" width="800"/>

#### 2. Run command 
<details>
<summary><b>Open Cypress: </b>by 'npx cypress open'. E2E Tesing >> Choose a browser as 'Chrome' >> Select '2e2/scripts/test_filledForm' spec 'e2eTest_register.cy.js' to run spec >> Waiting for test results.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/f3e8a031-7d7d-41ed-a11f-167f3dddc142" alt="how-to-run-2-1" width="800"/>
</details>

<details>
<summary><b>Run test from command: </b>by 'npm run register' which set as scripts in file 'package.json' to run test from spec file `e2eTest_register.cy.js` >> Waiting for test results with video recording.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/748d69d7-43f9-48c6-bdde-481a8ec7a5a0" alt="how-to-run-2-2" width="800"/>
</details>


## How To Set Test Case Criteria

After running the spec, the script from file `test_registerAndLogin.js` in folder `cypress/support/test_scripts` will get the criteria value from the sheet with the same name as the test case name that is set in `e2eTestCaseArray` in the Excel file name: `testCaseCriteria_register.xlsx` in the folder: `cypress/fixtures/testCaseCriteria` and convert the criteria value as an object array to control actions of filled form 'Signup' and check the result is 'success' or 'failed'.

<details>
<summary><b>Scripts: </b>Get test case criteria value from Excel to test filled form 'Signup' base on 'login|result' and 'signup|result'. </summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/3c2c2d61-3a40-46cb-9d08-5cbc62297e70" alt="criterial-1" width="800"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/85036dac-8428-4dd4-a12f-b670188985cb" alt="criterial-2" width="800"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/a38e9ed3-50b6-434d-91c5-33487b43452e" alt="criterial-3" width="800"/>
</details>

***

### Test Cases Array: Criteria Keys & Sample Values 

* **type:** Test case type which is 'register'
* **testCaseName:** Test case name starts with 'reg_' (e.g. 'reg_01')

**e.g.** e2eTestCaseArray = [{ type: 'register',   testCaseName: 'reg_01' }]

***

### Test Cases Criteria: Criteria Keys & Sample Values 

* **action: (Required)** Action to do in 'Signup / Login' page which is 'signup' 
* **login|email:** Email for signup in 'Signup / Login' page.  (e.g. 'automated.test@mail.com')
* **login|name:**  Name for signup in 'Signup / Login' page. (e.g. 'Automated Test')
* **login|result: (Required)** Result after clicking 'Signup' button in 'Signup / Login' page. (e.g. 'success')
  * **success:** Result of signup has to 'success' and go to page filled account informations form.
  * **failed-exist:** Result of signup has to 'failed' with shows the incorrect email or password after clicking the 'Signup' button.
  * **failed-formatEmail:**  Result of signup has to 'failed' with email input shows 'Please include an '@' in the email address..' after clicking the 'Signup' button.
  * **failed-filledEmail:**  Result of signup has to 'failed' with email input shows 'Please fill out this field.' after clicking the 'Signup' button.
  * **failed-filledName:**  Result of signup has to 'failed' with name input shows 'Please fill out this field.' after clicking the 'Signup' button.
* **signup|title:** Title of this account. (e.g. 'Mr.')
* **signup|Name:** Name of this account will reference from name for signup in 'Signup / Login' page. (e.g. 'Automated Test')
* **signup|email:** Email of this account from email for signup in 'Signup / Login' page which can't changes.(e.g. 'automated.test@mail.com')
* **signup|password:** Password of this account. (e.g. 'automatedTest')
* **signup|day:** Day from date of birth of this account. (e.g. '1')
* **signup|month:**  Month from date of birth of this account.  (e.g. 'January')
* **signup|year:**  Year from date of birth of this account.  (e.g. '1999')
* **signup|newsletter:** Checkbox for 'Sign up for our news letter!' (e.g. 'check'/'uncheck')
* **signup|specialoffer:** Checkbox for 'Receive spectial offer's from our parthers!' (e.g. 'check'/'uncheck')
* **signup|firstname:** First name of this account. (e.g. 'Automated')
* **signup|lastname:** Last name of this account. (e.g. 'Test')
* **signup|company:** Company of this account. (e.g. 'Tester Company')
* **signup|address:** Address line 1 of this account. (e.g. '001, AA Building BB Street')
* **signup|address2:** Address line 2 of this account. (e.g. 'CC District')
* **signup|country:** Country of this account. (e.g. 'United States')
* **signup|state:** State of this account. (e.g. 'New York')
* **signup|city:** City of this account. (e.g. 'New York')
* **signup|zipcode:** Zipcode of this account. (e.g. '10001')
* **signup|mobile:** Mobile number of this account. (e.g. '00000000001')
* **signup|result:** Result after clicking 'Create Account' button in account information form. (e.g. 'success')
  * **success:** Result of filled account information form has to 'success' and go to create account page.
  * **failed-dateOfBirth:** Result of filled account information form has to 'failed' and not go to create account page.
* **signup|action:** Action after create account success. (e.g. 'logout')
  * **logout:** Logout from the new account.
  * **delete:** Delete the new account.

## Test Case: reg_01

**Test Case:** reg_01

**Test Case Type:** Test Function (Positive) 

**Test Case Detail:**  Signup with the unregistered email address and correct signup details then delete the new account after signup.

**Expected Result:** After click login, verify that 'Logged in as username' is visible and after click ‘Delete Account’ button, delete account succussfuly with verify that 'ACCOUNT DELETED!' is visible.

<details>
<summary><b>Test Case Criteria</b></summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/771078fb-cc22-4068-9ef1-54191c854ff8" alt="reg_01-test-case-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/afa9f4a4-04dd-4b1d-a358-cf88d76b6a80" alt="reg_01-test-case-02" width="1000"/>
</details>

**Test Step Video:** [Youtube](https://youtu.be/yj741Sh6x14)

**Test Step Image:**
<details>
<summary><b>1. Signup:</b>  Visit 'Signup/Login' page. Signup with the unregistered email address.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/6429c85e-5140-422c-9511-8f9910797be2" alt="reg_01-01" width="1000"/>
</details>

<details>
<summary><b>2. Account information:</b> Filled account information form with correct account information details.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/3ba137fd-21b9-43d4-aa9d-864304b16b9d" alt="reg_01-02-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/426a6288-28b2-4b05-889e-a4cb4a80a284" alt="reg_01-03" width="1000"/>

<b>Note:</b> This was captured from test step video. When captured image(1st pic) from step in cypress open can't see seleted value of dropdown date og birth.
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/2e394e56-04dc-40b5-b824-b5cd768c895a" alt="reg_01-02-02" width="1000"/>
</details>

<details>
<summary><b>3. Check:</b> Check created account success and check login with the new account successfully.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/edd2c772-dfa8-4890-a757-43c7b1c2528e" alt="reg_01-04" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/77136120-22d1-4880-8603-f8f52c7c3d75" alt="reg_01-05" width="1000"/>
</details>

<details>
<summary><b>4. Delete:</b> Delete the new account by clicking ‘Delete Account’ in the menu header.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/b16d925e-0099-45a7-a679-f516035ea665" alt="reg_01-06" width="1000"/>
</details>

<details>
<summary><b>5. Check:</b> Check delete account success and already logout after deleting the account.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/680fde0d-4254-40a4-9147-97b53f8dba6b" alt="reg_01-07" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/b9015446-8db7-47f6-b354-f6118f21043d" alt="reg_01-08" width="1000"/>
</details>

## Test Case: reg_02

**Test Case:** reg_02

**Test Case Type:** Test Function (Positive) 

**Test Case Detail:**  Signup with already the registered email address.

**Expected Result:** Under the signup form shows a message 'Email Address already exist!' after clicking the signup button.

<details>
<summary><b>Test Case Criteria</b></summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/75aba102-cbc9-4855-a17b-75bfb69e1cdc" alt="reg_02-test-case" width="1000"/>
</details>

**Test Step Video:** [Youtube](https://youtu.be/yj741Sh6x14?t=101)

**Test Step Image:**
<details>
<summary><b>1. Signup:</b> Visit 'Signup/Login' page. Signup with the already registered email address.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/f19741e0-721e-4a8e-9c54-a6d0db2ac79b" alt="reg_02-01" width="1000"/>
</details>

<details>
<summary><b>2. Check:</b> Under the signup form shows a message 'Email Address already exist!' after clicking the signup button.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/aed5e3dd-796a-4df1-8195-5c4007075628" alt="reg_02-02" width="1000"/>
</details>


## Test Case: reg_03

**Test Case:** reg_03

**Test Case Type:** Test Function (Negative) 

**Test Case Detail:**  Signup with the incorect format of email address.

**Expected Result:** After click signup button, email input shows a message 'Please include an '@' in the email address..'

<details>
<summary><b>Test Case Criteria</b></summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/fbb2f0a6-f67b-4922-b190-3187294ed87e" alt="reg_03-test-case" width="1000"/>
</details>

**Test Step Video:** [Youtube](https://youtu.be/yj741Sh6x14?t=124)

**Test Step Image:**
<details>
<summary><b>1. Signup:</b> Visit 'Signup/Login' page. Signup with the incorect format of email address.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/f7e5e62d-95ab-4176-b416-91afe45e8fe0" alt="reg_03-01" width="1000"/>
</details>

<details>
<summary><b>2. Check:</b> Email input shows a message 'Please include an '@' in the email address..' after clicking the signup button.</summary>
<b>Note:</b> Image(2nd pic) was captured from test step video. When captured image(1st pic) from step in cypress open can't see input validation message.
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/45b2d458-f191-44d6-96c3-43d9092c03a2" alt="reg_03-02-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/f1775c07-106d-4efc-9714-7758f691a0d4" alt="reg_03-02-02" width="1000"/>
</details>

## Test Case: reg_04

**Test Case:** reg_04

**Test Case Type:** Test Function (Negative) 

**Test Case Detail:**  Signup with a filled-only email.

**Expected Result:** After click 'Signup' button, name input shows a validation message 'Please fill out this field.'

<details>
<summary><b>Test Case Criteria</b></summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/3dc900be-a86a-4bd5-b595-c9be796603e7" alt="reg_04-test-case" width="1000"/>
</details>

**Test Step Video:** [Youtube](https://youtu.be/yj741Sh6x14?t=143)

**Test Step Image:**
<details>
<summary><b>1. Signup:</b> Visit 'Signup/Login' page. Signup with a filled-only email.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/6737598c-8439-4cf0-b982-f07ff35f10e1" alt="reg_04-01" width="1000"/> 
</details>

<details>
<summary><b>2. Check:</b> Name input shows a message 'Please fill out this field.' after clicking the signup button.</summary>
<b>Note:</b> Image(2nd pic) was captured from test step video. When captured image(1st pic) from step in cypress open can't see input validation message.
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/b812eec3-aac9-48e1-aec5-7f80b0f095e0" alt="reg_04-02-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/1739bd30-5488-4b26-a9db-5f16c5b1fce8" alt="reg_04-02-02" width="1000"/>
</details>


## Test Case: reg_05

**Test Case:** reg_05

**Test Case Type:** Test Function (Negative) 

**Test Case Detail:**  Signup with a filled-only name.

**Expected Result:** After click 'Signup' button, email input shows a validation message 'Please fill out this field.'

<details>
<summary><b>Test Case Criteria</b></summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/127d26f9-bfaf-48de-a8ce-8be6026c7f48" alt="reg_05-test-case" width="1000"/>
</details>

**Test Step Video:** [Youtube](https://youtu.be/yj741Sh6x14?t=161)

**Test Step Image:**
<details>
<summary><b>1. Signup:</b> Visit 'Signup/Login' page. Signup with a filled-only name.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/fd45596c-9c1d-48c3-8538-400885dbbb4a" alt="reg_05-01" width="1000"/>
</details>

<details>
<summary><b>2. Check:</b> Email input shows a message 'Please fill out this field.' after clicking the signup button.</summary>
<b>Note:</b> Image(2nd pic) was captured from test step video. When captured image(1st pic) from step in cypress open can't see input validation message.
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/9bbd2e69-24ff-411b-8e5b-4de3ea5312de" alt="reg_05-02-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/1065819e-ca43-4278-b03b-8e332f5cbb5d" alt="reg_05-02-02" width="1000"/>
</details>


## Test Case: reg_06

**Test Case:** reg_06

**Test Case Type:** Test Function (Negative) 

**Test Case Detail:**  Signup with the unregistered email address and an incorrect format Date of birth.

**Expected Result:** After clicking the button 'Create Account button', should not create an account successfully because the date of birth is wrong format.

**Note:** The website doesn't check this case. So the result returns as failed.

<details>
<summary><b>Test Case Criteria</b></summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/422ad0f0-9db2-40de-abe5-e69b3bf59eb2" alt="reg_06-test-case-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/6372e6c0-668c-471a-a9e4-a101dd099290" alt="reg_06-test-case-02" width="1000"/>
</details>

**Test Step Video:** [Youtube](https://youtu.be/yj741Sh6x14?t=178)

**Test Step Image:**
<details>
<summary><b>1. Signup:</b> Visit 'Signup/Login' page. Signup with the unregistered email address.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/26e5ca2f-3d62-472f-a804-669e20208087" alt="reg_06-01" width="1000"/>
</details>

<details>
<summary><b>2. Account information:</b> Filled account information form with correct account information details except Date of birth as ‘31 February 1999’.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/0db0dec5-60c2-4dcf-8f59-da49a43cfe92" alt="reg_06-02-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/dca382f1-0e5c-4af1-9bf2-7dd2d1e3bf3c" alt="reg_06-03" width="1000"/>

<b>Note:</b> This was captured from test step video. When captured image(1st pic) from step in cypress open can't see seleted value of dropdown date og birth.
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/aaea7a77-0740-42f4-817b-ee2d73fe4b63" alt="reg_06-02-02" width="1000"/>
</details>

<details>
<summary><b>3. Check:</b> Check shouldn’t created account success after clicking button ‘Create Account’</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/847dc04a-fc3e-4c37-a0bb-50ca293137c3" alt="reg_06-04" width="1000"/>
</details>


## Test Case: reg_07

**Test Case:** reg_07

**Test Case Type:** Test Function (Positive) 

**Test Case Detail:**  Signup with the unregistered email address and correct account information with different name from signup form then delete the new account after signup.  

**Expected Result:** After click login, verify that 'Logged in as username' is visible and after click ‘Delete Account’ button, delete account succussfuly with verify that 'ACCOUNT DELETED!' is visible.

<details>
<summary><b>Test Case Criteria</b></summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/450382c8-8d6b-488a-a288-5bd24b29ff3a" alt="reg_07-test-case-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/17f42863-225b-428d-b052-a573ce98926a" alt="reg_07-test-case-02" width="1000"/>
</details>

**Test Step Video:** [Youtube](https://youtu.be/yj741Sh6x14?t=251)

**Test Step Image:**
<details>
<summary><b>1. Signup:</b>  Visit 'Signup/Login' page. Signup with the unregistered email address.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/9e182a22-617b-4433-9ece-5c63069d6b09" alt="reg_07-01" width="1000"/>
</details>

<details>
<summary><b>2. Account information:</b> Filled account information form with the  correct account information details but fill in the name which different from the name in the signup form on 'Signup/Login' page.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/2e43cad2-5abd-4ded-90a9-ec94d5a59b19" alt="reg_07-02" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/7b6de157-4d5a-436d-ba66-c02b67a52f8d" alt="reg_07-03" width="1000"/>
</details>

<details>
<summary><b>3. Check:</b> Check created account success and check login with the new account successfully with the account name filled in the account information form.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/4cf19a87-75f0-4af0-a349-4c90c427063e" alt="reg_07-04" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/82de2976-f51a-4e31-bf79-3198a90234f6" alt="reg_07-05" width="1000"/>
</details>

<details>
<summary><b>4. Delete:</b> Delete the new account by clicking ‘Delete Account’ in the menu header.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/114cda38-3ccb-44ab-a54d-8ee34e7ab212" alt="reg_07-06" width="1000"/>
</details>

<details>
<summary><b>5. Check:</b> Check delete account success and already logout after deleting the account.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/b1b889c0-2b42-4bed-87b3-a2a195af23ae" alt="reg_07-07" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/5b2bce1e-d87c-4c50-93d5-5eeca863d18f" alt="reg_07-08" width="1000"/>
</details>



