# Test Case: Login

## Test Cases: About

**All Test Cases Test Steps Video:** [Video (Youtube)](https://youtu.be/6Ldwqt-qWTA) 

| Name  | Test Case Type | Test Step  |  Detail  |  Expected Result  | 
| ------------- |:-------------:|:-------------:|:-------------:|:-------------:|
| login_01      | Test Function (Positive)    | [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Login#test-case-login_01) <br> [Test Step: Video (Youtube)](https://youtu.be/6Ldwqt-qWTA)    |Login with the correct email and the correct password.  | After click login, verify that 'Logged in as username' is visible   |
| login_02      | Test Function (Positive)    |  [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Login#test-case-login_02) <br> [Test Step: Video (Youtube)](https://youtu.be/6Ldwqt-qWTA?t=61)   | Login with the correct email and the correct password then logout.  | After click logout,  verify that user is navigated to login page   |
| login_03      | Test Function (Positive)    |   [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Login#test-case-login_03) <br> [Test Step: Video (Youtube)](https://youtu.be/6Ldwqt-qWTA?t=112)  | Login with the incorrect email and the correct password.  |  Under the login form shows a message 'Your email or password is incorrect!'  after clicking the login button.  |
| login_04      | Test Function (Positive)    |  [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Login#test-case-login_04) <br> [Test Step: Video (Youtube)](https://youtu.be/6Ldwqt-qWTA?t=150)   | Login with the correct email and the incorrect password.  |  Under the login form shows a message 'Your email or password is incorrect!'  after clicking the login button.  |
| login_05      | Test Function (Positive)    |  [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Login#test-case-login_05) <br> [Test Step: Video (Youtube)](https://youtu.be/6Ldwqt-qWTA?t=181)   | Login with a filled-only email.  |  After click login, password input shows a message 'Please fill out this field.'  |
| login_06      | Test Function (Positive)    |  [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Login#test-case-login_06) <br> [Test Step: Video (Youtube)](https://youtu.be/6Ldwqt-qWTA?t=213)   |  Login with a filled-only password. |  After click login, email input shows a message 'Please fill out this field.'  |

## How To Set Test Case Criteria

## Test Case: login_01

**Test Case:** login_01

**Test Case Type:** Test Function (Positive) 

**Test Case Detail:**  Login with the correct email and the correct password.

**Expected Result:** After click login, verify that 'Logged in as username' is visible

<details>
<summary><b>Test Case Criteria</b></summary>
<img src="" alt="login_01-test-case" width="1000"/>
</details>

**Test Step Video:** [Youtube](https://youtu.be/6Ldwqt-qWTA)

**Test Step Image:**
<details>
<summary><b>1. Visit:</b> Visit 'Signup/Login' page.</summary>
<img src="" alt="login_01-01" width="1000"/>
</details>

<details>
<summary><b>2. Login:</b> Login with the correct email and the correct password.</summary>
<img src="" alt="login_01-02" width="1000"/>
</details>

<details>
<summary><b>3. Home:</b> Check login success.</summary>
<img src="" alt="login_01-03" width="1000"/>
</details>