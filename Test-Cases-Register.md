## Test Cases: About

**All Test Cases Test Steps Video:** [Video (Youtube)](https://youtu.be/77xdBmJIfP4) 

| Name  | Test Case Type | Test Step  |  Detail  |  Expected Result  | 
| ------------- |:-------------:|:-------------:|:-------------:|:-------------:|
| reg_01      | Test Function (Positive)    |  [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Register#test-case-register_01) <br> [Test Step: Video (Youtube)](https://youtu.be/77xdBmJIfP4)   |  Signup with the unregistered email address and correct signup details then delete the new account after signup.    |  - After click 'Create Account button' button, create account succussfuly with verify that 'ACCOUNT CREATED!' is visible. <br> - After click ‘Delete Account’ button, delete account succussfuly with verify that 'ACCOUNT DELETED!' is visible.   |
| reg_02      | Test Function (Positive)    |  [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Register#test-case-register_02) <br> [Test Step: Video (Youtube)](https://youtu.be/77xdBmJIfP4?t=113)   |  Signup with already the registered email address.   |   Under the signup form shows a message 'Email Address already exist!'  after clicking the signup button.  |
| reg_03      | Test Function (Negative)    |  [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Register#test-case-register_03) <br> [Test Step: Video (Youtube)](https://youtu.be/77xdBmJIfP4?t=144)   |  Signup with the incorect format of email address.   |  After click signup button, email input shows a message 'Please include an '@' in the email address..'  |
| reg_04      | Test Function (Negative)    |  [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Register#test-case-register_05) <br> [Test Step: Video (Youtube)](https://youtu.be/77xdBmJIfP4?t=214)   |  Signup with a filled-only email.  |  After click 'Signup' button, name input shows a validation message 'Please fill out this field.'   |
| reg_05      | Test Function (Negative)    |  [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Register#test-case-register_05) <br> [Test Step: Video (Youtube)](https://youtu.be/77xdBmJIfP4?t=214)   |  Login with a filled-only name.   |   After click 'Signup' button, email input shows a validation message 'Please fill out this field.'  |
| reg_06      | Test Function (Negative)    |   [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Register#test-case-register_06) <br> [Test Step: Video (Youtube)](https://youtu.be/77xdBmJIfP4?t=245)  |  Signup with the unregistered email address and an incorrect format Date of birth.   |   After clicking the button 'Create Account button', should not create an account successfully because the date of birth is wrong format.  |

## How To Set Test Case Criteria

## Test Case: reg_01

**Test Case:** reg_01

**Test Case Type:** Test Function (Positive) 

**Test Case Detail:**  Signup with the unregistered email address and correct signup details then delete the new account after signup.

**Expected Result:** After click login, verify that 'Logged in as username' is visible

<details>
<summary><b>Test Case Criteria</b></summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/771078fb-cc22-4068-9ef1-54191c854ff8" alt="reg_01-test-case-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/afa9f4a4-04dd-4b1d-a358-cf88d76b6a80" alt="reg_01-test-case-02" width="1000"/>
</details>

**Test Step Video:** [Youtube](https://youtu.be/6Ldwqt-qWTA)

**Test Step Image:**
<details>
<summary><b>1. Signup:</b>  Visit 'Signup/Login' page. Signup with the unregistered email address.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/6429c85e-5140-422c-9511-8f9910797be2" alt="reg_01-01" width="1000"/>
</details>

<details>
<summary><b>2. Filled:</b> Filled signup form with correct signup details.</summary>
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
<summary><b>5. Delete:</b> Delete the new account by clicking ‘Delete Account’ in the menu header.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/b16d925e-0099-45a7-a679-f516035ea665" alt="reg_01-07" width="1000"/>
</details>

<details>
<summary><b>6. Check:</b> Check delete account success and already logout after deleting the account.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/680fde0d-4254-40a4-9147-97b53f8dba6b" alt="reg_01-08" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/b9015446-8db7-47f6-b354-f6118f21043d" alt="reg_01-09" width="1000"/>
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

**Test Step Video:** [Youtube](https://youtu.be/77xdBmJIfP4?t=113)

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

**Test Step Video:** [Youtube](https://youtu.be/77xdBmJIfP4?t=144)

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

**Test Step Video:** [Youtube](https://youtu.be/77xdBmJIfP4?t=182)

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

**Test Step Video:** [Youtube](https://youtu.be/77xdBmJIfP4?t=214)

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

**Test Step Video:** [Youtube](https://youtu.be/77xdBmJIfP4?t=245)

**Test Step Image:**
<details>
<summary><b>1. Signup:</b> Visit 'Signup/Login' page. Signup with the unregistered email address.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/26e5ca2f-3d62-472f-a804-669e20208087" alt="reg_06-01" width="1000"/>
</details>

<details>
<summary><b>2. Filled:</b> Filled signup form with correct signup details except Date of birth as ‘31 February 1999’.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/0db0dec5-60c2-4dcf-8f59-da49a43cfe92" alt="reg_06-02-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/dca382f1-0e5c-4af1-9bf2-7dd2d1e3bf3c" alt="reg_06-03" width="1000"/>

<b>Note:</b> This was captured from test step video. When captured image(1st pic) from step in cypress open can't see seleted value of dropdown date og birth.
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/aaea7a77-0740-42f4-817b-ee2d73fe4b63" alt="reg_06-02-02" width="1000"/>
</details>

<details>
<summary><b>3. Check:</b> Check shouldn’t created account success after clicking button ‘Create Account’</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/847dc04a-fc3e-4c37-a0bb-50ca293137c3" alt="reg_06-04" width="1000"/>
</details>






