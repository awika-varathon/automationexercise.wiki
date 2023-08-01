## About

**All Test Cases Test Steps Video:** [Video (Youtube)](https://youtu.be/kxK-GpYHJ5E)
| Name  | Test Case Type | Test Step  |  Detail  |  Expected Result  | 
| ------------- |:-------------:|:-------------:|:-------------:|:-------------:|
| sub_01      | Test Function (Positive)    |  [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Subscription#test-case-sub_01) <br> [Test Step: Video (Youtube)](https://youtu.be/kxK-GpYHJ5E)  | Visit 'Home' page and filled form 'Subscription' with an email address. | Filled form 'Subscription' success. |
| sub_02      | Test Function (Positive)    |  [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Subscription#test-case-sub_02) <br> [Test Step: Video (Youtube)](https://youtu.be/kxK-GpYHJ5E?t=40)  | Visit 'Products' page and filled form 'Subscription' with an email address. | Filled form 'Subscription' success. |
| sub_03      | Test Function (Positive)    |  [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Subscription#test-case-sub_03) <br> [Test Step: Video (Youtube)](https://youtu.be/kxK-GpYHJ5E?t=65)  | Visit 'Cart' page and filled form 'Subscription' with an email address. | Filled form 'Subscription' success. |
| sub_04      | Test Function (Positive)    |  [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Subscription#test-case-sub_04) <br> [Test Step: Video (Youtube)](https://youtu.be/kxK-GpYHJ5E?t=79)  | Visit 'Signin / Login' page and filled form 'Subscription' with an email address. | Filled form 'Subscription' success. |
| sub_05      | Test Function (Positive)    |  [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Subscription#test-case-sub_05) <br> [Test Step: Video (Youtube)](https://youtu.be/kxK-GpYHJ5E?t=94)  | Visit 'Test Cases' page and filled form 'Subscription' with an email address. | Filled form 'Subscription' success. |
| sub_06      | Test Function (Positive)    |  [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Subscription#test-case-sub_06) <br> [Test Step: Video (Youtube)](https://youtu.be/kxK-GpYHJ5E?t=109)  | Visit 'API Testing' page and filled form 'Subscription' with an email address. | Filled form 'Subscription' success. |
| sub_07      | Test Function (Positive)    |  [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Subscription#test-case-sub_07) <br> [Test Step: Video (Youtube)](https://youtu.be/kxK-GpYHJ5E?t=125)  | Visit 'Contact Us' page and filled form 'Subscription' with an email address. | Filled form 'Subscription' success. |
| sub_08      | Test Function (Positive)    |  [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Subscription#test-case-sub_08) <br> [Test Step: Video (Youtube)](https://youtu.be/kxK-GpYHJ5E?t=139)  | Visit 'Home' page and filled form 'Subscription' with the incorect format of email address. | After click submit button, email input shows a message 'Please include an '@' in the email address..' |
| sub_09      | Test Function (Positive)    |  [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Subscription#test-case-sub_09) <br> [Test Step: Video (Youtube)](https://youtu.be/kxK-GpYHJ5E?t=170)  | Visit 'Home' page and filled form 'Subscription' without an email address. | After click submit button, email input shows a validation message 'Please fill out this field.' |

## How To Run Test

#### 1. Open spec file `e2eTest_subscription.cy.js` in folder `cypress/e2e/scripts/test_filledForm` Set test case in e2eTestCaseArray based on test case type 'subscription' to loop test all test cases that set in array and save changes.
<img src="" alt="how-to-run-1" width="800"/>

#### 2. Run command 
<details>
<summary><b>Open Cypress: </b>by 'npx cypress open'. E2E Tesing >> Choose a browser as 'Chrome' >> Select '2e2/scripts/test_filledForm' spec 'e2eTest_subscription.cy.js' to run spec >> Waiting for test results.</summary>
<img src="" alt="how-to-run-2-1" width="800"/>
</details>

<details>
<summary><b>Run test from command: </b>by 'npm run subscription' which set as scripts in file 'package.json' to run test from spec file `e2eTest_subscription.cy.js` >> Waiting for test results with video recording.</summary>
<img src="" alt="how-to-run-2-2" width="800"/>
</details>

## How To Set Test Case Criteria

After running the spec, the script from file `test_subscription.js` in folder `cypress/support/test_scripts` will get the website page config from file `websiteMenuConfig.json` in folder `cypress/fixtures/configJSON` as the object to visit page, fill form 'Subscription', and check the result is 'success' or 'failed'. 


<details>
<summary><b>Scripts: </b>Get website page config as object to visit page, fill form 'Subscription' base on 'result'.</summary>
<img src="" alt="criterial-1" width="800"/>
<img src="" alt="criterial-2" width="800"/>
</details>

<details>
<summary><b>Config: </b>The website page config from file 'websiteMenuConfig.json'</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/8bd312ff-47ee-4d00-81f3-29d5cf642338" alt="config-1" width="800"/>
</details>

***

### Test Cases Array: Criteria Keys & Sample Values 
* **type:** Test case type which is 'subscription'.
* **testCaseName:** Test case name starts with 'sub_'. (e.g. 'sub_01')
* **page:** Object key to get the website page config.  (e.g. 'homepage')
* **email:** Email to fill the form. (e.g. 'homepage@mail.com')
* **result:** Result of this subscription test case. (e.g. 'success')
  * **success:** Result of subscription has to 'success' after clicking the submit button. 
  * **failed-formatEmail:** Result of subscription has to 'failed' with email input shows 'Please include an '@' in the email address..' after clicking the sumbit button.
  * **failed-filledEmail:** Result of subscription has to 'failed' with email input shows 'Please fill out this field.' after clicking the submit button.


**e.g.** e2eTestCaseArray = [{ type: 'subscription', testCaseName: 'sub_01', page: 'homepage', email: 'homepage@mail.com', result: 'success'}]


## Test Case: sub_01

**Test Case:** sub_01

**Test Case Type:** Test Function (Positive) 

**Test Case Detail:** Visit 'Home' page and filled form 'Subscription' with an email address.

**Expected Result:** Filled form 'Subscription' success.

**Test Case Criteria:** { type: 'subscription', testCaseName: 'sub_01', page: 'homepage', email: 'homepage@mail.com', result: 'success'}

**Test Step Video:** [Youtube](https://youtu.be/kxK-GpYHJ5E)

**Test Step Image:**
<details>
<summary><b>1. Visit:</b> Visit 'Home' page and scoll down to 'Subscription' form.</summary>
<img src="" alt="sub_01-01" width="1000"/>
</details>

<details>
<summary><b>2. Subscription: </b> Filled form 'Subscription' with an email address.</summary>
<img src="" alt="sub_01-02" width="1000"/>
</details>

<details>
<summary><b>3. Check:</b> Check submit form 'Subscription' success.</summary>
<img src="" alt="sub_01-03" width="1000"/>
</details>

## Test Case: sub_02

**Test Case:** sub_02

**Test Case Type:** Test Function (Positive) 

**Test Case Detail:** Visit 'Products' page and filled form 'Subscription' with an email address.

**Expected Result:** Filled form 'Subscription' success.

**Test Case Criteria:** { type: 'subscription', testCaseName: 'sub_02', page: 'products', email: 'products@mail.com', result: 'success'  }

**Test Step Video:** [Youtube](https://youtu.be/kxK-GpYHJ5E?t=40)

**Test Step Image:**
<details>
<summary><b>1. Visit:</b> Visit 'Products' page and scoll down to 'Subscription' form.</summary>
<img src="" alt="sub_02-01" width="1000"/>
</details>

<details>
<summary><b>2. Subscription: </b> Filled form 'Subscription' with an email address.</summary>
<img src="" alt="sub_02-02" width="1000"/>
</details>

<details>
<summary><b>3. Check:</b> Check submit form 'Subscription' success.</summary>
<img src="" alt="sub_02-03" width="1000"/>
</details>


## Test Case: sub_03

**Test Case:** sub_03

**Test Case Type:** Test Function (Positive) 

**Test Case Detail:** Visit 'Cart' page and filled form 'Subscription' with an email address.

**Expected Result:** Filled form 'Subscription' success.

**Test Case Criteria:** { type: 'subscription', testCaseName: 'sub_03', page: 'cart', email: 'cart@mail.com', result: 'success'  }

**Test Step Video:** [Youtube](https://youtu.be/kxK-GpYHJ5E?t=65)

**Test Step Image:**
<details>
<summary><b>1. Visit:</b> Visit 'Cart' page and scoll down to 'Subscription' form.</summary>
<img src="" alt="sub_03-01" width="1000"/>
</details>

<details>
<summary><b>2. Subscription: </b> Filled form 'Subscription' with an email address.</summary>
<img src="" alt="sub_03-02" width="1000"/>
</details>

<details>
<summary><b>3. Check:</b> Check submit form 'Subscription' success.</summary>
<img src="" alt="sub_03-03" width="1000"/>
</details>


## Test Case: sub_04

**Test Case:** sub_04

**Test Case Type:** Test Function (Positive) 

**Test Case Detail:** Visit 'Signin / Login' page and filled form 'Subscription' with an email address.

**Expected Result:** Filled form 'Subscription' success.

**Test Case Criteria:** { type: 'subscription', testCaseName: 'sub_04', page: 'login', email: 'login@mail.com', result: 'success'  }

**Test Step Video:** [Youtube](https://youtu.be/kxK-GpYHJ5E?t=79)

**Test Step Image:**
<details>
<summary><b>1. Visit:</b> Visit 'Signin / Login' page and scoll down to 'Subscription' form.</summary>
<img src="" alt="sub_04-01" width="1000"/>
</details>

<details>
<summary><b>2. Subscription: </b> Filled form 'Subscription' with an email address.</summary>
<img src="" alt="sub_04-02" width="1000"/>
</details>

<details>
<summary><b>3. Check:</b> Check submit form 'Subscription' success.</summary>
<img src="" alt="sub_04-03" width="1000"/>
</details>


## Test Case: sub_05

**Test Case:** sub_05

**Test Case Type:** Test Function (Positive) 

**Test Case Detail:** Visit 'Test Cases' page and filled form 'Subscription' with an email address.

**Expected Result:** Filled form 'Subscription' success.

**Test Case Criteria:** { type: 'subscription', testCaseName: 'sub_05', page: 'test_cases', email: 'test-cases@mail.com', result: 'success'  }

**Test Step Video:** [Youtube](https://youtu.be/kxK-GpYHJ5E?t=94)

**Test Step Image:**
<details>
<summary><b>1. Visit:</b> Visit 'Test Cases' page and scoll down to 'Subscription' form.</summary>
<img src="" alt="sub_05-01" width="1000"/>
</details>

<details>
<summary><b>2. Subscription: </b> Filled form 'Subscription' with an email address.</summary>
<img src="" alt="sub_05-02" width="1000"/>
</details>

<details>
<summary><b>3. Check:</b> Check submit form 'Subscription' success.</summary>
<img src="" alt="sub_05-03" width="1000"/>
</details>


## Test Case: sub_06

**Test Case:** sub_06

**Test Case Type:** Test Function (Positive) 

**Test Case Detail:** Visit 'API Testing' page and filled form 'Subscription' with an email address.

**Expected Result:** Filled form 'Subscription' success.

**Test Case Criteria:** { type: 'subscription', testCaseName: 'sub_06', page: 'api_testing', email: 'api-testing@mail.com', result: 'success'  }

**Test Step Video:** [Youtube](https://youtu.be/kxK-GpYHJ5E?t=109)

**Test Step Image:**
<details>
<summary><b>1. Visit:</b> Visit 'API Testing' page and scoll down to 'Subscription' form.</summary>
<img src="" alt="sub_06-01" width="1000"/>
</details>

<details>
<summary><b>2. Subscription: </b> Filled form 'Subscription' with an email address.</summary>
<img src="" alt="sub_06-02" width="1000"/>
</details>

<details>
<summary><b>3. Check:</b> Check submit form 'Subscription' success.</summary>
<img src="" alt="sub_06-03" width="1000"/>
</details>


## Test Case: sub_07

**Test Case:** sub_07

**Test Case Type:** Test Function (Positive) 

**Test Case Detail:** Visit 'Contact Us' page and filled form 'Subscription' with an email address.

**Expected Result:** Filled form 'Subscription' success.

**Test Case Criteria:** { type: 'subscription', testCaseName: 'sub_07', page: 'contact_us', email: 'contact-us@mail.com', result: 'success'  }

**Test Step Video:** [Youtube](https://youtu.be/kxK-GpYHJ5E?t=125)

**Test Step Image:**
<details>
<summary><b>1. Visit:</b> Visit ‘Contact Us’ page and scoll down to 'Subscription' form.</summary>
<img src="" alt="sub_06-01" width="1000"/>
</details>

<details>
<summary><b>2. Subscription: </b> Filled form 'Subscription' with an email address.</summary>
<img src="" alt="sub_06-02" width="1000"/>
</details>

<details>
<summary><b>3. Check:</b> Check submit form 'Subscription' success.</summary>
<img src="" alt="sub_06-03" width="1000"/>
</details>


## Test Case: sub_08

**Test Case:** sub_08

**Test Case Type:** Test Function (Negative)

**Test Case Detail:** Visit 'Home' page and filled form 'Subscription' with the incorect format of email address.

**Expected Result:** After click submit button, email input shows a message 'Please include an '@' in the email address..'

**Test Case Criteria:** { type: 'subscription', testCaseName: 'sub_08', page: 'homepage', email: 'homepage.mail.com' , result: 'failed-formatEmail' }

**Test Step Video:** [Youtube](https://youtu.be/kxK-GpYHJ5E?t=139)

**Test Step Image:**
<details>
<summary><b>1. Visit:</b> Visit ‘Home’ page and scoll down to 'Subscription' form.</summary>
<img src="" alt="sub_08-01" width="1000"/>
</details>

<details>
<summary><b>2. Subscription: </b> Filled form 'Subscription' with the incorect format of email address.</summary>
<img src="" alt="sub_08-02" width="1000"/>
</details>

<details>
<summary><b>3. Check:</b>  Email input shows a message 'Please include an '@' in the email address..' after clicking the submit button.</summary>
<img src="" alt="sub_08-03" width="1000"/>
</details>


## Test Case: sub_09

**Test Case:** sub_09

**Test Case Type:** Test Function (Negative)

**Test Case Detail:** Visit 'Home' page and filled form 'Subscription' without an email address.

**Expected Result:** After click submit button, email input shows a validation message 'Please fill out this field.'

**Test Case Criteria:** { type: 'subscription', testCaseName: 'sub_09', page: 'homepage', email: '' , result: 'failed-filledEmail' }

**Test Step Video:** [Youtube](https://youtu.be/kxK-GpYHJ5E?t=170)

**Test Step Image:**
<details>
<summary><b>1. Visit:</b> Visit ‘Home’ page and scoll down to 'Subscription' form.</summary>
<img src="" alt="sub_09-01" width="1000"/>
</details>

<details>
<summary><b>2. Subscription: </b> Not filled form 'Subscription' then click submit.</summary>
<img src="" alt="sub_09-02" width="1000"/>
</details>

<details>
<summary><b>3. Check:</b>  Email input shows a message 'Please fill out this field.' after clicking the submit button.</summary>
<img src="" alt="sub_09-03" width="1000"/>
</details>