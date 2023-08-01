## About

**All Test Cases Test Steps Video:** [Video (Youtube)](https://www.youtube.com/watch?v=Z4-Ke1biY28) 

| Name  | Test Case Type | Test Step  |  Detail  |  Expected Result  | 
| ------------- |:-------------:|:-------------:|:-------------:|:-------------:|
| contact_01     | Test Function (Positive)    | [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Contact-Us#test-case-contact_01) <br> [Test Step: Video (Youtube)](https://www.youtube.com/watch?v=Z4-Ke1biY28) | Filled form 'Contact Us' with name, email address,  subject, message, and upload image and upload image then click the button ‘OK’ in the alert popup to confirm submit form. | Filled form 'Contact Us' success. |
| contact_02     | Test Function (Positive)    | [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Contact-Us#test-case-contact_02) <br> [Test Step: Video (Youtube)](https://youtu.be/Z4-Ke1biY28?t=51) | Filled form 'Contact Us' with only email address and upload image then click the button ‘OK’ in the alert popup to confirm submit form. | Filled form 'Contact Us' success. |
| contact_03     | Test Function (Positive)    | [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Contact-Us#test-case-contact_03) <br> [Test Step: Video (Youtube)](https://youtu.be/Z4-Ke1biY28?t=84) | Filled form 'Contact Us' with name, email address,  subject, message, and upload image then click the button ‘Cancel’ in the alert popup to cancel submit form. | Not show message submit form 'Contact Us' success. |
| contact_04     | Test Function (Positive)    | [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Contact-Us#test-case-contact_04) <br> [Test Step: Video (Youtube)](https://youtu.be/Z4-Ke1biY28?t=110) | Filled form 'Contact Us' with name, the incorect format of email address, subject and message. | After click submit button, email input shows a message 'Please include an '@' in the email address..' |
| contact_05     | Test Function (Positive)    | [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Contact-Us#test-case-contact_05) <br> [Test Step: Video (Youtube)](https://youtu.be/Z4-Ke1biY28?t=135) | Filled form 'Contact Us' with only name, subject and message. | After click submit button, email input shows a validation message 'Please fill out this field.' |

## How To Run Test

#### 1. Open spec file `e2eTest_contact.cy.js` in folder `cypress/e2e/scripts/test_filledForm` Set test case in e2eTestCaseArray based on test cases: contact to loop test all test cases that set in array and save changes.
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/3fd0c70a-f78a-42f8-a142-a3b1efcbdd08" alt="how-to-run-1" width="800"/>


#### 2. Run command 
<details>
<summary><b>Open Cypress: </b>by 'npx cypress open'. E2E Tesing >> Choose a browser as 'Chrome' >> Select '2e2/scripts/test_filledForm' spec 'e2eTest_contact.cy.js' to run spec >> Waiting for test results.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/8c1d78b0-9f9f-4ea1-8430-a68eb221f9b1" alt="how-to-run-2-1" width="800"/>
</details>

<details>
<summary><b>Run test from command: </b>by 'npm run contact' which set as scripts in file 'package.json' to run test from spec file `e2eTest_contact.cy.js` >> Waiting for test results with video recording.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/720571e3-855e-4f89-aa40-bb27e4bd0fba" alt="how-to-run-2-2" width="800"/>
</details>


## How To Set Test Case Criteria

After running the spec, the script from file `test_contactUs.js` in folder `cypress/support/test_scripts` will get the criteria value from the sheet with the same name as the test case name that is set in `e2eTestCaseArray` in the Excel file name: `testCaseCriteria_contact.xlsx` in the folder: `cypress/fixtures/testCaseCriteria` and convert the criteria value as an object array to control actions of filled form 'Contact Us' and check the result is 'success' or 'failed'.

<details>
<summary><b>Scripts: </b>Get test case criteria value from Excel to test filled form 'Contact Us' base on contact|result </summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/ce721007-c2e3-4552-bf7f-9eb9bd58041e" alt="criterial-1" width="800"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/74fed82b-ac1d-4cc8-bd89-8fedd001c743" alt="criterial-2" width="800"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/eea00bc1-2951-4a4b-80fd-296c32dc5397" alt="criterial-3" width="800"/>
</details>

***

### Test Cases Array: Criteria Keys & Sample Values 

* **type:** Test case type which is 'contact'
* **testCaseName:** Test case name starts with 'contact_' (e.g. 'contact_01')

**e.g.** e2eTestCaseArray = [{ type: 'contact',    testCaseName: 'contact_01' }]

***

### Test Cases Criteria: Criteria Keys & Sample Values 
* **contact|name :** Name to fill the form.  (e.g. 'Automated Test')
* **contact|email :** Email to fill the form. (e.g. 'automated.test@mail.com')
* **contact|subject :** Subject to fill the form. (e.g. 'Test filled contact us.')
* **contact|message :** Message to fill the form. (e.g. 'Test filled contact us with test message.')
* **contact|file  :** File name to attach with the form which is in the folder 'cypress/fixtures/testCaseCriteria/upload'. (e.g. 'test-upload.jpg')
* **contact|result  :**  Result of this contact test case. (e.g. 'success')
  * **success:** Result of contact has to 'success' by clicking the button 'OK' in the alert popup to confirm submit form. 
  * **cancel:** Result of contact has to 'success' by clicking the button 'Cancel' in the alert popup to cancel submit form. 
  * **failed-format-contact|email:**  Result of contact has to 'failed' with email input shows 'Please include an '@' in the email address..' after clicking the sumbit button.
  * **failed-filled-contact|email:**  Result of contact has to 'failed' with email input shows 'Please fill out this field.' after clicking the submit button.

## Test Case: contact_01

**Test Case:** contact_01

**Test Case Type:** Test Function (Positive) 

**Test Case Detail:**  Filled form 'Contact Us' with name, email address,  subject, message, and upload image and upload image then click the button ‘OK’ in the alert popup to confirm submit form.

**Expected Result:** Filled form 'Contact Us' success.

<details>
<summary><b>Test Case Criteria</b></summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/3b6b7eee-8c3c-40ed-84ef-ad4a74eb56cd" alt="contact_01-test-case" width="1000"/>
</details>

**Test Step Video:** [Youtube](https://www.youtube.com/watch?v=Z4-Ke1biY28)

**Test Step Image:**

<details>
<summary><b>1. Contact Us:</b> Visit 'Contact Us' page and fill form ‘Contact Us’ with name, email address, subject, message, and upload image.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/1ab749cf-822e-4523-8ee1-ff2c8eee8e90" alt="contact_01-01" width="1000"/>
</details>

<details>
<summary><b>2. Alert Popup:</b> Click the button ‘OK’ in the alert popup to confirm submit form.</summary>
<b>Note:</b> Image(2nd pic) was captured from the website by manuel test. When captured image(1st pic) from step in cypress open can't see alert popup.
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/4bcfb45f-83e5-4cdd-be3e-9e06d6ee564d" alt="contact_01-02-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/f17936ec-cb47-41f0-bf5d-a4b7d81a6059" alt="contact_01-02-02" width="1000"/>
</details>

<details>
<summary><b>3. Check:</b> Check submit form 'Contact Us' success.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/65ab4e9e-33ef-42d2-a01f-7cb281c5f7e1" alt="contact_01-03" width="1000"/>
</details>

<details>
<summary><b>4. Home:</b> Click the button ‘Home’ to back to ‘Home’ page.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/840cbe34-756c-47be-b1fd-fc224c0a792c" alt="contact_01-04" width="1000"/>
</details>


## Test Case: contact_02

**Test Case:** contact_02

**Test Case Type:** Test Function (Positive) 

**Test Case Detail:**  Filled form 'Contact Us' with only email address and upload image then click the button ‘OK’ in the alert popup to confirm submit form.

**Expected Result:** Filled form 'Contact Us' success.

<details>
<summary><b>Test Case Criteria</b></summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/16754dd9-afd3-41be-a83f-21a253b991fe" alt="contact_02-test-case" width="1000"/>
</details>

**Test Step Video:** [Youtube](https://youtu.be/Z4-Ke1biY28?t=51)

**Test Step Image:**

<details>
<summary><b>1. Contact Us:</b> Visit 'Contact Us' page and fill form ‘Contact Us’ with only email address.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/507f11a0-fe33-4767-b657-0be776338adb" alt="contact_02-01" width="1000"/>
</details>

<details>
<summary><b>2. Alert Popup:</b> Click the button ‘OK’ in the alert popup to confirm submit form.</summary>
<b>Note:</b> Image(2nd pic) was captured from the website by manuel test. When captured image(1st pic) from step in cypress open can't see alert popup.
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/ba12095b-d1fb-4daf-8434-cd48f68d07d9" alt="contact_02-02-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/d92827af-fe04-424e-aa04-628f8db9f60e" alt="contact_02-02-02" width="1000"/>
</details>

<details>
<summary><b>3. Check:</b> Check submit form 'Contact Us' success.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/2bcf0d77-c588-433e-be4b-949bdccb9256" alt="contact_02-03" width="1000"/>
</details>

<details>
<summary><b>4. Home:</b> Click the button ‘Home’ to back to ‘Home’ page.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/fcb257a1-c6b4-4ced-85cb-664c532abc43" alt="contact_02-04" width="1000"/>
</details>


## Test Case: contact_03

**Test Case:** contact_03

**Test Case Type:** Test Function (Negative)

**Test Case Detail:**  Filled form 'Contact Us' with name, email address,  subject, message, and upload image then click the button ‘Cancel’ in the alert popup to cancel submit form.

**Expected Result:** Not show message submit form 'Contact Us' success.

<details>
<summary><b>Test Case Criteria</b></summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/f5b91209-6ad6-461d-ad3f-d59993dbcfe8" alt="contact_03-test-case" width="1000"/>
</details>

**Test Step Video:** [Youtube](https://youtu.be/Z4-Ke1biY28?t=84)

**Test Step Image:**

<details>
<summary><b>1. Contact Us:</b> Visit 'Contact Us' page and fill form ‘Contact Us’ with name, email address, subject, message, and upload image.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/7c7430a1-2463-42b8-9a60-11faae91b231" alt="contact_03-01" width="1000"/>
</details>

<details>
<summary><b>2. Alert Popup:</b> Click the button ‘Cancel’ in the alert popup to cancel submit form.</summary>
<b>Note:</b> Image(2nd pic) was captured from the website by manuel test. When captured image(1st pic) from step in cypress open can't see alert popup.
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/18df79fb-9f86-4971-8e1b-a0091bb540a2" alt="contact_03-02-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/fab9e7f7-e52d-4827-9a8c-acc2b0a6ebbf" alt="contact_03-02-02" width="1000"/>
</details>

<details>
<summary><b>3. Check:</b> Check not show message submit form 'Contact Us' success.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/5c97fbef-1699-48d2-9ca0-4c574ccd8a38" alt="contact_03-03" width="1000"/>
</details>


## Test Case: contact_04

**Test Case:** contact_04

**Test Case Type:** Test Function (Negative) 

**Test Case Detail:**  Filled form 'Contact Us' with name, the incorect format of email address, subject and message.

**Expected Result:** After click submit button, email input shows a message 'Please include an '@' in the email address..'

<details>
<summary><b>Test Case Criteria</b></summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/bc65c56d-2221-4bf6-931b-725d0639483d" alt="contact_04-test-case" width="1000"/>
</details>

**Test Step Video:** [Youtube](https://youtu.be/Z4-Ke1biY28?t=110)

**Test Step Image:**

<details>
<summary><b>1. Contact Us:</b> Visit 'Contact Us' page and fill form ‘Contact Us’ with name, the incorect format of email address, subject and message.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/11f1168b-5fd6-4774-9922-86f191fa8bd1" alt="contact_04-01" width="1000"/>
</details>

<details>
<summary><b>2. Check:</b> Email input shows a message 'Please include an '@' in the email address..' after clicking the submit button.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/99df830c-1462-4b49-9b84-a8a8257342e2" alt="contact_04-02" width="1000"/>
</details>


## Test Case: contact_05

**Test Case:** contact_05

**Test Case Type:** Test Function (Negative) 

**Test Case Detail:**  Filled form 'Contact Us' with only name, subject and message.

**Expected Result:** After click submit button, email input shows a validation message 'Please fill out this field.'

<details>
<summary><b>Test Case Criteria</b></summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/0040d6d8-cc10-4f11-8567-29b2cd6f65a7" alt="contact_05-test-case" width="1000"/>
</details>

**Test Step Video:** [Youtube](https://youtu.be/Z4-Ke1biY28?t=135)

**Test Step Image:**

<details>
<summary><b>1. Contact Us:</b> Visit 'Contact Us' page and fill form ‘Contact Us’ with only name, subject and message.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/5b3986f8-2497-4559-9311-b6418c58cb0a" alt="contact_05-01" width="1000"/>
</details>

<details>
<summary><b>2. Check:</b> Email input shows a message 'Please fill out this field.' after clicking the submit button.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/04c41859-f089-4725-bb99-781934523556" alt="contact_05-02" width="1000"/>
</details>
