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
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/4588a32b-a3bd-47b2-ac79-3bef163d92bc" alt="how-to-run-1" width="800"/>

#### 2. Run command 
<details>
<summary><b>Open Cypress: </b>by 'npx cypress open'. E2E Tesing >> Choose a browser as 'Chrome' >> Select '2e2/scripts/test_filledForm' spec 'e2eTest_subscription.cy.js' to run spec >> Waiting for test results.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/90d54e43-6722-4381-851c-8b52dde97b7e" alt="how-to-run-2-1" width="800"/>
</details>


<details>
<summary><b>Run test from command: </b>by 'npm run subscription' which set as scripts in file 'package.json' to run test from spec file `e2eTest_subscription.cy.js` >> Waiting for test results with video recording.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/959eb168-0867-474b-ba20-1de691543d6c" alt="how-to-run-2-2" width="800"/>
</details>


## How To Set Test Case Criteria

After running the spec, the script from file `test_subscription.js` in folder `cypress/support/test_scripts` will get the website page config from file `websiteMenuConfig.json` in folder `cypress/fixtures/configJSON` as the object to visit page, fill form 'Subscription', and check the result is 'success' or 'failed'. 


<details>
<summary><b>Scripts: </b>Get website page config as object to visit page, fill form 'Subscription' base on 'result'.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/38e7c19e-802e-4542-922f-b085cbb6c1e0" alt="criterial-1" width="800"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/cbf30c39-f8d3-4485-a8c8-e0d0d5780e3d" alt="criterial-2" width="800"/>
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
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/6553de6c-a174-4422-9788-cd33eb356301" alt="sub_01-01" width="1000"/>
</details>

<details>
<summary><b>2. Subscription: </b> Filled form 'Subscription' with an email address.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/6e404925-a5bb-4067-b747-84f12abafcaf" alt="sub_01-02" width="1000"/>
</details>

<details>
<summary><b>3. Check:</b> Check submit form 'Subscription' success.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/7ab54249-5cac-4b6c-ada6-035948502515" alt="sub_01-03" width="1000"/>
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
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/d18c57ce-1d43-4606-ad5a-645185cb9471" alt="sub_02-01" width="1000"/>
</details>

<details>
<summary><b>2. Subscription: </b> Filled form 'Subscription' with an email address.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/b9466bf6-9112-49f7-bc53-da1af91065a8" alt="sub_02-02" width="1000"/>
</details>

<details>
<summary><b>3. Check:</b> Check submit form 'Subscription' success.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/03830262-779c-4794-8414-751906ea1168" alt="sub_02-03" width="1000"/>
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
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/80aa3bd7-f7f6-495b-a42e-b0637f214590" alt="sub_03-01" width="1000"/>
</details>

<details>
<summary><b>2. Subscription: </b> Filled form 'Subscription' with an email address.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/6f22f300-5eda-4629-a1fe-87221447a388" alt="sub_03-02" width="1000"/>
</details>

<details>
<summary><b>3. Check:</b> Check submit form 'Subscription' success.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/93b3e70e-0af6-40d3-885a-b13af4624007" alt="sub_03-03" width="1000"/>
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
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/f8b58d32-4c29-4522-bfa2-92a1c5fc6526" alt="sub_04-01" width="1000"/>
</details>

<details>
<summary><b>2. Subscription: </b> Filled form 'Subscription' with an email address.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/398634c1-d806-4683-9727-4d4e628bc8a8" alt="sub_04-02" width="1000"/>
</details>

<details>
<summary><b>3. Check:</b> Check submit form 'Subscription' success.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/5a5947f9-ad2c-4301-b3c2-2bcb2c668cd3" alt="sub_04-03" width="1000"/>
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
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/646018cb-85d6-4b38-97ed-e4d79e1c3449" alt="sub_05-01" width="1000"/>
</details>

<details>
<summary><b>2. Subscription: </b> Filled form 'Subscription' with an email address.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/6098e622-1dfd-4c21-b359-03a9c8731bb3" alt="sub_05-02" width="1000"/>
</details>

<details>
<summary><b>3. Check:</b> Check submit form 'Subscription' success.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/ec2e513b-b4ec-4807-97a5-60bebb533953" alt="sub_05-03" width="1000"/>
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
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/9c404520-7b2b-4d18-bc19-9c38519abc14" alt="sub_06-01" width="1000"/>
</details>

<details>
<summary><b>2. Subscription: </b> Filled form 'Subscription' with an email address.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/628749bd-aea6-4434-af8b-07e86702718a" alt="sub_06-02" width="1000"/>
</details>

<details>
<summary><b>3. Check:</b> Check submit form 'Subscription' success.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/68a8ff5f-31b3-406e-8aec-c94c8298b294" alt="sub_06-03" width="1000"/>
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
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/4d6cedd2-4a9b-4a94-a250-137f3115581c" alt="sub_06-01" width="1000"/>
</details>

<details>
<summary><b>2. Subscription: </b> Filled form 'Subscription' with an email address.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/14ebf51d-8848-4569-a5b1-46288b66ef90" alt="sub_06-02" width="1000"/>
</details>

<details>
<summary><b>3. Check:</b> Check submit form 'Subscription' success.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/5c5fcc2b-c1e1-4dd1-a78a-0af4864085d5" alt="sub_06-03" width="1000"/>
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
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/bb3b7032-4f9c-46ae-bca7-631c0fcce646" alt="sub_08-01" width="1000"/>
</details>

<details>
<summary><b>2. Subscription: </b> Filled form 'Subscription' with the incorect format of email address.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/c4e1525f-9cbb-46c6-bd1b-5db851b3f2db" alt="sub_08-02" width="1000"/>
</details>

<details>
<summary><b>3. Check:</b>  Email input shows a message 'Please include an '@' in the email address..' after clicking the submit button.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/5b582d99-cd3c-4032-ab5f-189815460369" alt="sub_08-03" width="1000"/>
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
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/d1933c1d-aaa0-47c1-aa07-7c9baa1c141a" alt="sub_09-01" width="1000"/>
</details>

<details>
<summary><b>2. Subscription: </b> Not filled form 'Subscription' then click submit.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/320b5223-7264-4177-8ca3-6fa4664c2b78" alt="sub_09-02" width="1000"/>
</details>

<details>
<summary><b>3. Check:</b>  Email input shows a message 'Please fill out this field.' after clicking the submit button.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/97b0c784-139e-4644-9b73-ccc92742bb3a" alt="sub_09-03" width="1000"/>
</details>

