## About

**All Test Cases Test Steps Video:** [Video (Youtube)](https://youtu.be/vAxq4SQkbwM) 

| Name  | Test Case Type | Test Step  |  Detail  |  Expected Result  | 
| ------------- |:-------------:|:-------------:|:-------------:|:-------------:|
| visit_01      | Test Function (Positive)    |  [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Visit#test-case-visit_01) <br> [Test Step: Video (Youtube)](https://youtu.be/vAxq4SQkbwM)   | Visit and check elements in "Home" page. |  Visiting correct url and all elements in "Home" page exist. |
| visit_02      | Test Function (Positive)    |  [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Visit#test-case-visit_02) <br> [Test Step: Video (Youtube)](https://youtu.be/vAxq4SQkbwM?t=56)   | Visit and check elements in "Products" page.  | Visiting correct url and all elements in "Products" page exist.  |
| visit_03      | Test Function (Positive)    |  [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Visit#test-case-visit_03) <br> [Test Step: Video (Youtube)](https://youtu.be/vAxq4SQkbwM?t=87)   | Visit and check elements in "Cart" page. | Visiting correct url and all elements in "Cart" page exist.  |
| visit_04      | Test Function (Positive)    |   [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Visit#test-case-visit_04) <br> [Test Step: Video (Youtube)](https://youtu.be/vAxq4SQkbwM?t=113)  | Visit and check elements in "Signup / Login" page. | Visiting correct url and all elements in "Signup / Login" page exist.  |
| visit_05      | Test Function (Positive)    |  [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Visit#test-case-visit_05) <br> [Test Step: Video (Youtube)](https://youtu.be/vAxq4SQkbwM?t=141)   | Visit and check elements in "Test Cases" page.  | Visiting correct url and all elements in "Test Cases" page exist.  |
| visit_06      | Test Function (Positive)    |  [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Visit#test-case-visit_06) <br> [Test Step: Video (Youtube)](https://youtu.be/vAxq4SQkbwM?t=170)   | Visit and check elements in "API Testing" page. |  Visiting correct url and all elements in "API Testing" page page exist. |
| visit_07      | Test Function (Positive)    |  [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Visit#test-case-visit_07) <br> [Test Step: Video (Youtube)](https://youtu.be/vAxq4SQkbwM?t=197)   | Visit and check elements in "Contact Us" page. |  Visiting correct url and all elements in "Contact Us" page exist. |
| visit_08      | Test Function (Positive)    |  [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Visit#test-case-visit_07) <br> [Test Step: Video (Youtube)](https://youtu.be/vAxq4SQkbwM?t=230)   | Visit and check elements in "Video Tutorials" page. |  Visiting correct url of "Video Tutorials" page. <br> (**Note:** No check elemnet because  menu “Video Tutorials” links to Youtube page which have to check the element cross pass iframe element.)  |

## How To Run Test

#### 1. Open spec file `e2eTest_visit.cy.js` in folder `cypress/e2e/scripts/test_checkElements` Set test case in e2eTestCaseArray based on test case type 'visit' to loop test all test cases that set in array and save changes.
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/53f3bc84-8e31-4fd1-9233-54623c33d9c4" alt="how-to-run-1" width="800"/>

#### 2. Run command 
<details>
<summary><b>Open Cypress: </b>by 'npx cypress open'. E2E Tesing >> Choose a browser as 'Chrome' >> Select '2e2/scripts/test_checkElements' spec 'e2eTest_visit.cy.js' to run spec >> Waiting for test results.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/d1382b06-65aa-4c2a-a668-32c3c3a9f7aa" alt="how-to-run-2-1" width="800"/>
</details>

<details>
<summary><b>Run test from command: </b>by 'npm run visit' which set as scripts in file 'package.json' to run test from spec file `e2eTest_visit.cy.js` >> Waiting for test results with video recording.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/32b2097f-0bf7-47e9-aa29-596f146c61c2" alt="how-to-run-2-2" width="800"/>
</details>

## How To Set Test Case Criteria

After running the spec, the script from file `test_visit.js` in folder `cypress/support/test_scripts/test_checkElements` will get the website page config from file `websiteMenuConfig.json` in folder `cypress/fixtures/configJSON` as the object to click the menu header, check the URL, and loop check elements in the page are exist or contain text by using the value from key 'page' from each test case in e2eTestCaseArray as key to get the object of website page config. And at the end of the script, scripts will collect all failed cases of check URLs and elements are not exist or do not contain text as error messages and return failed test results. 

<details>
<summary><b>Scripts: </b>Get website page config as object to click menu header and check url and elements in page.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/9a9bff61-df62-470c-a124-31bca796454d" alt="criterial-1" width="800"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/89a1e04a-86cb-4724-9c06-cd24c8e35597" alt="criterial-2" width="800"/>
</details>

<details>
<summary><b>Config: </b>The website page config from file 'websiteMenuConfig.json'</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/8bd312ff-47ee-4d00-81f3-29d5cf642338" alt="config-1" width="800"/>
</details>

***

### Test Cases Array: Criteria Keys & Sample Values 
* **type:** Test case type which is 'visit'
* **testCaseName:** Test case name starts with 'visit_' (e.g. 'visit_01')
* **page:** Object key to get the website page config  (e.g. 'homepage')

**e.g.** e2eTestCaseArray = [{ type: 'visit', testCaseName: 'visit_01', page: "homepage" }]


## Test Case: visit_01

**Test Case:** visit_01

**Test Case Type:** Test Function (Positive) 

**Test Case Detail:**  Visit and check elements in “Home” page.

**Expected Result:** Visiting correct url and all elements in “Home” page exist.

**Test Case Criteria:** { type: 'visit', testCaseName: 'visit_01', page: "homepage" }

**Test Step Video:** [Youtube](https://youtu.be/vAxq4SQkbwM)

**Test Step Image:**
<details>
<summary><b>1. Visit:</b> Visit home page and visit "Home" page by clicked menu "Home"</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/4ede05d2-6409-47c1-8f95-fd249762ea0a" alt="visit_01-01" width="1000"/>
</details>

<details>
<summary><b>2. Check:</b> Check url is "Home" page and elements in "Home" page exist.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/b9de1332-a556-444a-b285-f3e892fa3573" alt="visit_01-02" width="1000"/>
</details>


## Test Case: visit_02

**Test Case:** visit_02

**Test Case Type:** Test Function (Positive) 

**Test Case Detail:**  Visit and check elements in "Products" page.

**Expected Result:** Visiting correct url and all elements in "Products" page exist.

**Test Case Criteria:** { type: 'visit', testCaseName: 'visit_02', page: "products" }

**Test Step Video:** [Youtube](https://youtu.be/vAxq4SQkbwM?t=56)

**Test Step Image:**
<details>
<summary><b>1. Visit:</b> Visit home page and visit "Products" page by clicked menu "Products"</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/caab76a0-4b15-4345-bf1d-d2be49727321" alt="visit_02-01" width="1000"/>
</details>

<details>
<summary><b>2. Check:</b> Check url is "Products" page and elements in "Products" page exist.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/8660e678-f37e-4ae3-8497-73b505af336d" alt="visit_02-02" width="1000"/>
</details>

## Test Case: visit_03

**Test Case:** visit_03

**Test Case Type:** Test Function (Positive) 

**Test Case Detail:**  Visit and check elements in "Cart" page.

**Expected Result:** Visiting correct url and all elements in "Cart" page exist.

**Test Case Criteria:** { type: 'visit', testCaseName: 'visit_03', page: "cart" }

**Test Step Video:** [Youtube](https://youtu.be/vAxq4SQkbwM?t=87)

**Test Step Image:**
<details>
<summary><b>1. Visit:</b> Visit home page and visit "Cart" page by clicked menu "Cart"</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/edaa63bf-7aad-4aff-ac9c-ab129fa0404a" alt="visit_03-01" width="1000"/>
</details>

<details>
<summary><b>2. Check:</b> Check url is "Cart" page and elements in "Cart" page exist.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/7eba1603-7da1-4bb0-97e6-ede69e89aac6" alt="visit_03-02" width="1000"/>
</details>

## Test Case: visit_04

**Test Case:** visit_04

**Test Case Type:** Test Function (Positive) 

**Test Case Detail:**  Visit and check elements in "Signup / Login" page.

**Expected Result:** Visiting correct url and all elements in "Signup / Login" page exist.

**Test Case Criteria:** { type: 'visit', testCaseName: 'visit_04', page: "login" }

**Test Step Video:** [Youtube](https://youtu.be/vAxq4SQkbwM?t=113)

**Test Step Image:**
<details>
<summary><b>1. Visit:</b> Visit home page and visit "Signup / Login" page by clicked menu "Signup / Login"</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/bfed53ad-5da4-4ab6-9315-201d10ee9e80" alt="visit_04-01" width="1000"/>
</details>

<details>
<summary><b>2. Check:</b> Check url is "Signup / Login" page and elements in "Signup / Login" page exist.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/33b3ee37-2d7b-4777-8a0d-67a3649a9932" alt="visit_04-02" width="1000"/>
</details>

## Test Case: visit_05

**Test Case:** visit_05

**Test Case Type:** Test Function (Positive) 

**Test Case Detail:**  Visit and check elements in "Test Cases" page.

**Expected Result:** Visiting correct url and all elements in "Test Cases" page exist.

**Test Case Criteria:** { type: 'visit', testCaseName: 'visit_05', page: "test_cases" }

**Test Step Video:** [Youtube](https://youtu.be/vAxq4SQkbwM?t=141)

**Test Step Image:**
<details>
<summary><b>1. Visit:</b> Visit home page and visit "Test Cases" page by clicked menu "Test Cases"</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/8227ab8c-7149-4d29-a437-d761c9ba15bd" alt="visit_05-01" width="1000"/>
</details>

<details>
<summary><b>2. Check:</b> Check url is "Test Cases" page and elements in "Test Cases" page exist.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/f34d0eaa-4a62-4069-8d74-a6b35f27d7f2" alt="visit_05-02" width="1000"/>
</details>

## Test Case: visit_06

**Test Case:** visit_06

**Test Case Type:** Test Function (Positive) 

**Test Case Detail:**  Visit and check elements in "API Testing" page.

**Expected Result:** Visiting correct url and all elements in "API Testing" page exist.

**Test Case Criteria:** { type: 'visit', testCaseName: 'visit_06', page: "api_testing" }

**Test Step Video:** [Youtube](https://youtu.be/vAxq4SQkbwM?t=170)

**Test Step Image:**
<details>
<summary><b>1. Visit:</b> Visit home page and visit "API Testing" page by clicked menu "API Testing"</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/d39c7897-5e81-4288-8b9e-9cb0e475a47a" alt="visit_06-01" width="1000"/>
</details>

<details>
<summary><b>2. Check:</b> Check url is "API Testing" page and elements in "API Testing" page exist.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/ea5906e5-a8da-4465-ba2f-fa91981fae1b" alt="visit_06-02" width="1000"/>
</details>

## Test Case: visit_07

**Test Case:** visit_07

**Test Case Type:** Test Function (Positive) 

**Test Case Detail:**  Visit and check elements in "Contact Us" page.

**Expected Result:** Visiting correct url and all elements in "Contact Us" page exist.

**Test Case Criteria:** { type: 'visit', testCaseName: 'visit_07', page: "contact_us" }

**Test Step Video:** [Youtube](https://youtu.be/vAxq4SQkbwM?t=197)

**Test Step Image:**
<details>
<summary><b>1. Visit:</b> Visit home page and visit "Contact Us" page by clicked menu "Contact Us"</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/de4125aa-ab3f-4738-9fbc-68f409417e1b" alt="visit_07-01" width="1000"/>
</details>

<details>
<summary><b>2. Check:</b> Check url is "Contact Us" page and elements in "Contact Us" page exist.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/9ea9549e-c693-444c-9676-d3615214aef7" alt="visit_07-02" width="1000"/>
</details>

## Test Case: visit_08

**Test Case:** visit_08

**Test Case Type:** Test Function (Positive) 

**Test Case Detail:**  Visit and check elements in "Video Tutorials" page.

**Expected Result:** Visiting correct url of “Video Tutorials” page.

**Note:** No check elemnet because  menu "Video Tutorials" links to Youtube page which have to check the element cross pass iframe element.

**Test Case Criteria:** { type: 'visit', testCaseName: 'visit_08', page: "video_tutorials" }

**Test Step Video:** [Youtube](https://youtu.be/vAxq4SQkbwM?t=230)

**Test Step Image:**
<details>
<summary><b>1. Visit:</b> Visit home page and visit "Video Tutorials" page by clicked menu "Video Tutorials"</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/5bf965a6-d77e-4a90-9275-340390f60d91" alt="visit_08-01" width="1000"/>
</details>

<details>
<summary><b>2. Check:</b> Check url is "Video Tutorials" page.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/7ed9fa57-4e99-4358-bdae-ac57c8bd79c6" alt="visit_08-02" width="1000"/>
</details>






