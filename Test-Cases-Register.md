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
<img src="" alt="reg_01-test-case" width="1000"/>
</details>

**Test Step Video:** [Youtube](https://youtu.be/6Ldwqt-qWTA)

**Test Step Image:**
<details>
<summary><b>1. Signup:</b>  Visit 'Signup/Login' page. Signup with the unregistered email address.</summary>
<img src="" alt="reg_01-01" width="1000"/>
</details>

<details>
<summary><b>2. Filled:</b> Filled signup form with correct signup details.</summary>
<img src="" alt="reg_01-02" width="1000"/>
<img src="" alt="reg_01-03" width="1000"/>
</details>

<details>
<summary><b>3. Check:</b> Check created account success.</summary>
<img src="" alt="reg_01-04" width="1000"/>
</details>

<details>
<summary><b>4. Login:</b> Login with new account’s email and password. Check login success.</summary>
<img src="" alt="reg_01-05" width="1000"/>
<img src="" alt="reg_01-06" width="1000"/>
</details>

<details>
<summary><b>5. Delete:</b> Delete the new account by clicking ‘Delete Account’ in the menu header.</summary>
<img src="" alt="reg_01-07" width="1000"/>
</details>

<details>
<summary><b>6. Check:</b> Check delete account success.</summary>
<img src="" alt="reg_01-08" width="1000"/>
</details>

## Test Case: reg_02

**Test Case:** reg_02

**Test Case Type:** Test Function (Positive) 

**Test Case Detail:**  Signup with already the registered email address.

**Expected Result:** Under the signup form shows a message 'Email Address already exist!' after clicking the signup button.

<details>
<summary><b>Test Case Criteria</b></summary>
<img src="" alt="reg_02-test-case" width="1000"/>
</details>

**Test Step Video:** [Youtube](https://youtu.be/77xdBmJIfP4?t=113)

**Test Step Image:**
<details>
<summary><b>1. Signup:</b> Visit 'Signup/Login' page. Signup with the already registered email address.</summary>
<img src="" alt="reg_02-01" width="1000"/>
</details>

<details>
<summary><b>2. Check:</b> Under the signup form shows a message 'Email Address already exist!' after clicking the signup button.</summary>
<img src="" alt="reg_02-02" width="1000"/>
</details>


## Test Case: reg_03

**Test Case:** reg_03

**Test Case Type:** Test Function (Negative) 

**Test Case Detail:**  Signup with the incorect format of email address.

**Expected Result:** After click signup button, email input shows a message 'Please include an '@' in the email address..'

<details>
<summary><b>Test Case Criteria</b></summary>
<img src="" alt="reg_03-test-case" width="1000"/>
</details>

**Test Step Video:** [Youtube](https://youtu.be/77xdBmJIfP4?t=144)

**Test Step Image:**
<details>
<summary><b>1. Signup:</b> Visit 'Signup/Login' page. Signup with the incorect format of email address.</summary>
<img src="" alt="reg_03-01" width="1000"/>
</details>

<details>
<summary><b>2. Check:</b> Email input shows a message 'Please include an '@' in the email address..' after clicking the signup button.</summary>
<img src="" alt="reg_03-02" width="1000"/>
</details>


## Test Case: reg_04

**Test Case:** reg_04

**Test Case Type:** Test Function (Negative) 

**Test Case Detail:**  Signup with a filled-only email.

**Expected Result:** After click 'Signup' button, name input shows a validation message 'Please fill out this field.'

<details>
<summary><b>Test Case Criteria</b></summary>
<img src="" alt="reg_04-test-case" width="1000"/>
</details>

**Test Step Video:** [Youtube](https://youtu.be/77xdBmJIfP4?t=182)

**Test Step Image:**
<details>
<summary><b>1. Signup:</b> Visit 'Signup/Login' page. Signup with a filled-only email.</summary>
<img src="" alt="reg_04-01" width="1000"/>
</details>

<details>
<summary><b>2. Check:</b> Name input shows a message 'Please fill out this field.' after clicking the signup button.</summary>
<img src="" alt="reg_04-02" width="1000"/>
</details>


## Test Case: reg_05

**Test Case:** reg_05

**Test Case Type:** Test Function (Negative) 

**Test Case Detail:**  Signup with a filled-only name.

**Expected Result:** After click 'Signup' button, email input shows a validation message 'Please fill out this field.'

<details>
<summary><b>Test Case Criteria</b></summary>
<img src="" alt="reg_05-test-case" width="1000"/>
</details>

**Test Step Video:** [Youtube](https://youtu.be/77xdBmJIfP4?t=214)

**Test Step Image:**
<details>
<summary><b>1. Signup:</b> Visit 'Signup/Login' page. Signup with a filled-only name.</summary>
<img src="" alt="reg_05-01" width="1000"/>
</details>

<details>
<summary><b>2. Check:</b> Email input shows a message 'Please fill out this field.' after clicking the signup button.</summary>
<img src="" alt="reg_05-02" width="1000"/>
</details>


## Test Case: reg_06

**Test Case:** reg_06

**Test Case Type:** Test Function (Negative) 

**Test Case Detail:**  Signup with the unregistered email address and an incorrect format Date of birth.

**Expected Result:** After clicking the button 'Create Account button', should not create an account successfully because the date of birth is wrong format.

**Note:** The website doesn't check this case. So the result returns as failed.

<details>
<summary><b>Test Case Criteria</b></summary>
<img src="" alt="reg_06-test-case" width="1000"/>
</details>

**Test Step Video:** [Youtube](https://youtu.be/77xdBmJIfP4?t=245)

**Test Step Image:**
<details>
<summary><b>1. Signup:</b> Visit 'Signup/Login' page. Signup with the unregistered email address.</summary>
<img src="" alt="reg_06-01" width="1000"/>
</details>

<details>
<summary><b>2. Filled:</b> Filled signup form with correct signup details except Date of birth as ‘31 February 1999’.</summary>
<img src="" alt="reg_06-02" width="1000"/>
<img src="" alt="reg_06-03" width="1000"/>
</details>

<details>
<summary><b>3. Check:</b> Check shouldn’t created account success after clicking button ‘Create Account’</summary>
<img src="" alt="reg_06-04" width="1000"/>
</details>





