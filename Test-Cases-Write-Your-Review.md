## About

**All Test Cases Test Steps Video:** [Video (Youtube)](https://youtu.be/g1Y4dN7JLLs) 

| Name  | Test Case Type | Test Step  |  Detail  |  Expected Result  | 
| ------------- |:-------------:|:-------------:|:-------------:|:-------------:|
| review_01     | Test Function (Positive)    | [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Write-Your-Review#test-case-review_01) <br> [Test Step: Video (Youtube)](https://youtu.be/g1Y4dN7JLLs) | Filled form ‘Write Your Review’ of product ‘Blue Top’  with name, email address, and review message. | Filled form ‘Write Your Review’ of product success. |
| review_02     | Test Function (Positive)    | [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Write-Your-Review#test-case-review_02) <br> [Test Step: Video (Youtube)](https://youtu.be/g1Y4dN7JLLs?t=50) | Login with ‘automatedUser’ account before filled form ‘Write Your Review’ of product ‘Grunt Blue Slim Fit Jeans’ with name, email address, and review message. | Filled form ‘Write Your Review’ of product success. |
| review_03     | Test Function (Negative)    | [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Write-Your-Review#test-case-review_03) <br> [Test Step: Video (Youtube)](https://youtu.be/g1Y4dN7JLLs?t=111) | Filled form ‘Write Your Review’ of product ‘Blue Top’ with name, the incorect format of email address, and review message. | After click submit button, email input shows a message 'Please include an '@' in the email address..' |
| review_04     | Test Function (Negative)    | [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Write-Your-Review#test-case-review_04) <br> [Test Step: Video (Youtube)](https://youtu.be/g1Y4dN7JLLs?t=148) | Filled form ‘Write Your Review’ of product ‘Blue Top’ with only email address and review message. | After click submit button, name input shows a validation message 'Please fill out this field.' |
| review_05     | Test Function (Negative)    | [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Write-Your-Review#test-case-review_05) <br> [Test Step: Video (Youtube)](https://youtu.be/g1Y4dN7JLLs?t=181) | Filled form ‘Write Your Review’ of product ‘Blue Top’ with only name and review message. | After click submit button, email input shows a validation message 'Please fill out this field.' |
| review_06     | Test Function (Negative)    | [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Write-Your-Review#test-case-review_06) <br> [Test Step: Video (Youtube)](https://youtu.be/g1Y4dN7JLLs?t=220) | Filled form ‘Write Your Review’ of product ‘Blue Top’ with only name and email address. | After click submit button, review message input shows a validation message 'Please fill out this field.' |

## How To Run Test

#### 1. Open spec file `e2eTest_review.cy.js` in folder `cypress/e2e/scripts/test_filledForm` Set test case in e2eTestCaseArray based on test cases: review to loop test all test cases that set in array and save changes.
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/4f3b4be0-744e-42ec-919b-fe06779889db" alt="how-to-run-1" width="800"/>

#### 2. Run command 
<details>
<summary><b>Open Cypress: </b>by 'npx cypress open'. E2E Tesing >> Choose a browser as 'Chrome' >> Select '2e2/scripts/test_filledForm' spec 'e2eTest_review.cy.js' to run spec >> Waiting for test results.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/5f75cdd8-c708-4396-bd77-90344a240fe1" alt="how-to-run-2-1" width="800"/>
</details>

<details>
<summary><b>Run test from command: </b>by 'npm run review' which set as scripts in file 'package.json' to run test from spec file `e2eTest_review.cy.js` >> Waiting for test results with video recording.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/be147348-c2e1-4b6b-a8d3-6af46d7a6d22" alt="how-to-run-2-2" width="800"/>
</details>


## How To Set Test Case Criteria

After running the spec, the script from file `test_writeYourReview.js` in folder `cypress/support/test_scripts` will get the criteria value from the sheet with the same name as the test case name that is set in `e2eTestCaseArray` in the Excel file name: `testCaseCriteria_review.xlsx` in the folder: `cypress/fixtures/testCaseCriteria` and convert the criteria value as an object array to control actions of filled form 'Write Your Review' in view product detail page and check the result is 'success' or 'failed'.

<details>
<summary><b>Scripts: </b>Get test case criteria value from Excel to test filled form 'Write Your Review' base on 'review|result'. </summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/9f05b313-18cd-4f04-a96f-25993b4dcc69" alt="criterial-1" width="800"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/bca4e65b-ebc7-4c05-a00f-6aaf51fb63f2" alt="criterial-2" width="800"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/e7567f73-5e5d-4a14-a41c-84c56fae2ed3" alt="criterial-3" width="800"/>
</details>

<details>
<summary><b>Config: </b>User account details from file 'userConfig.json'</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/5872719c-e231-4701-b921-dbcc558800be" alt="config-2" width="800"/>
</details>

***

### Test Cases Array: Criteria Keys & Sample Values 

* **type:** Test case type which is 'review'
* **testCaseName:** Test case name starts with 'review_' (e.g. 'review_01')

**e.g.** e2eTestCaseArray = [{ type: 'review',    testCaseName: 'review_01' }]

***

### Test Cases Criteria: Criteria Keys & Sample Values 
* **loginAccount:(Optional)** Login with this 'username' details  before reviewing this product which 'username' has to have same key as object's key from file 'userConfig.json'. If not login before reviewing this product set as ''.  (e.g. 'automatedUser')
* **name:(Required)** This product's name has to have same name as product's name on website. (e.g. 'Blue Top')
* **review|name:(Optional)** Name to fill the form.  (e.g. 'Automated Test')
* **review|email:(Optional)** Email to fill the form. (e.g. 'automated.test@mail.com')
* **review|review:(Optional)** Review message to fill the form. (e.g. 'Test filled 'Write Your Review' form with test message.')
* **review|result:(Required)**  Result of this review test case. (e.g. 'success')
  * **success:** Result of review has to 'success' after clicking the submit button.
  * **failed-format-review|email:**  Result of review has to 'failed' with email input shows 'Please include an '@' in the email address..' after clicking the sumbit button.
  * **failed-filled-review|name:**  Result of review has to 'failed' with name input shows 'Please fill out this field.' after clicking the submit button.
  * **failed-filled-review|email:**  Result of review has to 'failed' with email input shows 'Please fill out this field.' after clicking the submit button.
  * **failed-filled-review|review:**  Result of review has to 'failed' with review message input shows 'Please fill out this field.' after clicking the submit button.
  
  
## Test Case: review_01

**Test Case:** review_01

**Test Case Type:** Test Function (Positive) 

**Test Case Detail:**  Filled form ‘Write Your Review’ of product ‘Blue Top’  with name, email address, and review message.

**Expected Result:** Filled form ‘Write Your Review’ of product success.

<details>
<summary><b>Test Case Criteria</b></summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/08054a71-053a-4040-a197-55fb6a6fa199" alt="review_01-test-case" width="1000"/>
</details>

**Test Step Video:** [Youtube](https://youtu.be/g1Y4dN7JLLs)

**Test Step Image:**

<details>
<summary><b>1. View Product:</b> Visit 'Home' page. View the product’s detail of ‘Blue Top’ by clicking the product card's button 'View Product' in ‘Feature items’ section.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/0d795682-722a-4cc5-acf9-ae4785c6a8fe" alt="review_01-01" width="1000"/>
</details>

<details>
<summary><b>2. Write Your Review:</b> Filled form ‘Write Your Review’ with name, email address, and review message.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/3d514d92-86e0-419a-9425-592a40a0de53" alt="review_01-02" width="1000"/>
</details>

<details>
<summary><b>3. Check:</b> Check submit form ‘Write Your Review’ success.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/1f0850d9-aaf0-47ca-98fd-ee96e60067c5" alt="review_01-03" width="1000"/>
</details>


## Test Case: review_02

**Test Case:** review_02

**Test Case Type:** Test Function (Positive) 

**Test Case Detail:**  Login with ‘automatedUser’ account before filled form ‘Write Your Review’ of product ‘Grunt Blue Slim Fit Jeans’ with name, email address, and review message.

**Expected Result:** Filled form ‘Write Your Review’ of product success.

<details>
<summary><b>Test Case Criteria</b></summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/d0b80cb3-86ff-451b-861a-53c71b9b4deb" alt="review_02-test-case" width="1000"/>
</details>

**Test Step Video:** [Youtube](https://youtu.be/g1Y4dN7JLLs?t=50)

**Test Step Image:**

<details>
<summary><b>1. Login:</b> Visit 'Signup/Login' page to login with ‘automatedUser’ and check login success.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/0fa45199-9e22-4fc6-9dfc-a994096d0ac9" alt="review_02-01-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/566285e9-0ae1-44ed-99a8-168702273ef7" alt="review_02-01-02" width="1000"/>
</details>

<details>
<summary><b>2. View Product:</b> Visit 'Home' page. View the product’s detail of ‘Grunt Blue Slim Fit Jeans’ by clicking the product card's button 'View Product' in ‘Feature items’ section.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/04c7c69e-b343-478d-ab96-1f24cf2bf376" alt="review_02-02" width="1000"/>
</details>

<details>
<summary><b>3. Write Your Review:</b> Filled form ‘Write Your Review’ with name, email, and review message.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/491c1ce4-8b4c-4c00-92e1-ebd7d15c3f07" alt="review_02-03" width="1000"/>
</details>

<details>
<summary><b>4. Check:</b> Check submit form ‘Write Your Review’ success.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/6c5ae99e-2d16-4547-9a08-a1454efbcdda" alt="review_02-04" width="1000"/>
</details>


## Test Case: review_03

**Test Case:** review_03

**Test Case Type:** Test Function (Negative) 

**Test Case Detail:**  Filled form ‘Write Your Review’ of product ‘Blue Top’ with name, the incorect format of email address, and review message.

**Expected Result:** After click submit button, email input shows a message 'Please include an '@' in the email address..'

<details>
<summary><b>Test Case Criteria</b></summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/7aecdb77-662b-4276-90e2-43a4207c898d" alt="review_03-test-case" width="1000"/>
</details>

**Test Step Video:** [Youtube](https://youtu.be/g1Y4dN7JLLs?t=111)

**Test Step Image:**

<details>
<summary><b>1. View Product:</b> Visit 'Home' page. View the product’s detail of ‘Blue Top’ by clicking the product card's button 'View Product' in ‘Feature items’ section.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/ead597d5-deff-406e-9f2b-84efd19d4c9d" alt="review_03-01" width="1000"/>
</details>

<details>
<summary><b>2. Write Your Review:</b> Filled form ‘Write Your Review’ with name, the incorect format of email address, and review message.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/b912a7d9-6667-411d-9dc1-043965278014" alt="review_03-02" width="1000"/>
</details>

<details>
<summary><b>3. Check:</b> Email input shows a message 'Please include an '@' in the email address..' after clicking the submit button.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/305fec20-3060-4034-b175-14f4892978e9" alt="review_03-03" width="1000"/>
</details>


## Test Case: review_04

**Test Case:** review_04

**Test Case Type:** Test Function (Negative) 

**Test Case Detail:**  Filled form ‘Write Your Review’ of product ‘Blue Top’ with only email address and review message.

**Expected Result:** After click submit button, name input shows a validation message 'Please fill out this field.'

<details>
<summary><b>Test Case Criteria</b></summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/5402866b-c785-477c-a7b4-bef992a4a536" alt="review_04-test-case" width="1000"/>
</details>

**Test Step Video:** [Youtube](https://youtu.be/g1Y4dN7JLLs?t=148)

**Test Step Image:**

<details>
<summary><b>1. View Product:</b> Visit 'Home' page. View the product’s detail of ‘Blue Top’ by clicking the product card's button 'View Product' in ‘Feature items’ section.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/65338fde-0a0f-44ce-9127-db89e84bf7f1" alt="review_04-01" width="1000"/>
</details>

<details>
<summary><b>2. Write Your Review:</b> Filled form ‘Write Your Review’ with only email address and review message.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/29e77acd-f14f-4152-9e5e-a42a49cf4c11" alt="review_04-02" width="1000"/>
</details>

<details>
<summary><b>3. Check:</b> Name input shows a message 'Please fill out this field.' after clicking the submit button.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/33f54b65-26c9-45f8-afd3-6688282e2667" alt="review_04-03" width="1000"/>
</details>


## Test Case: review_05

**Test Case:** review_05

**Test Case Type:** Test Function (Negative) 

**Test Case Detail:**  Filled form ‘Write Your Review’ of product ‘Blue Top’ with only name and review message.

**Expected Result:** After click submit button, email input shows a validation message 'Please fill out this field.'

<details>
<summary><b>Test Case Criteria</b></summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/fb224718-f7d4-4212-aa2f-a1806176da7e" alt="review_05-test-case" width="1000"/>
</details>

**Test Step Video:** [Youtube](https://youtu.be/g1Y4dN7JLLs?t=181)

**Test Step Image:**

<details>
<summary><b>1. View Product:</b> Visit 'Home' page. View the product’s detail of ‘Blue Top’ by clicking the product card's button 'View Product' in ‘Feature items’ section.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/406affb7-7d1c-421d-b2bb-d0a28da74621" alt="review_05-01" width="1000"/>
</details>

<details>
<summary><b>2. Write Your Review:</b> Filled form ‘Write Your Review’ with only name and review message.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/11b7031a-5509-441c-8190-5713241081eb" alt="review_05-02" width="1000"/>
</details>

<details>
<summary><b>3. Check:</b> Email input shows a message 'Please fill out this field.' after clicking the submit button.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/099451f9-3817-4662-bedc-03767fe4da8b" alt="review_05-03" width="1000"/>
</details>


## Test Case: review_06

**Test Case:** review_06

**Test Case Type:** Test Function (Negative) 

**Test Case Detail:**  Filled form ‘Write Your Review’ of product ‘Blue Top’ with only name and email address.

**Expected Result:** After click submit button, review message input shows a validation message 'Please fill out this field.'

<details>
<summary><b>Test Case Criteria</b></summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/19c63c5d-fba6-4df2-9efe-76364e1948bc" alt="review_06-test-case" width="1000"/>
</details>

**Test Step Video:** [Youtube](https://youtu.be/g1Y4dN7JLLs?t=220)

**Test Step Image:**

<details>
<summary><b>1. View Product:</b> Visit 'Home' page. View the product’s detail of ‘Blue Top’ by clicking the product card's button 'View Product' in ‘Feature items’ section.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/0c0ebe73-f10b-4eb5-a697-f8a87677ce2e" alt="review_06-01" width="1000"/>
</details>

<details>
<summary><b>2. Write Your Review:</b> Filled form ‘Write Your Review’ with only name and email address.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/79baaa61-df7f-4de5-afea-03221dcade67" alt="review_06-02" width="1000"/>
</details>

<details>
<summary><b>3. Check:</b> Review message input shows a message 'Please fill out this field.' after clicking the submit button.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/518be13e-3e20-41f1-bb5d-a2fb1b002204" alt="review_06-03" width="1000"/>
</details>

