## Test Cases: About

From the website's function, creating e2e test cases in 3 groups.

- Test Cases: Add
- Test Cases: Add-on
- Test Cases: Delete

**All Test Cases Test Steps Video:** Video Playlist [(Youtube)](https://www.youtube.com/playlist?list=PLftzT3wjXoLIBup0yJzwk3_OZWG9j_yoW)

| Name  | Test Case Type | Test Step  |  Detail  |  Expected Result  | 
| ------------- |:-------------:|:-------------:|:-------------:|:-------------:|
| order_01    | Test Function (Positive)    |  [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-order_01) <br> [Test Step: Video (Youtube)](https://youtu.be/72DwI2cRYHk)   | **Order:** <br>- Buy ‘Blue Top’ 1 qty  add product from ‘product card’ in 'Feature items' section. <br>**User Account:** automatedUser <br>**Paymen Account:** defaultCard <br>**Payment Result:** Success |  Buy ‘Blue Top’ of the correct 1 qty successfully with the invoice is correct with username and order summary.  |
| order_02    | Test Function (Positive)    |  [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-order_02) <br> [Test Step: Video (Youtube)](https://youtu.be/og8m_OhhtKA)   |**Order:** <br>- Buy ‘Blue Top’ 1 qty  add product from ‘product card’ in 'Recommended items' section. <br>**User Account:** automatedUser <br>**Paymen Account:** defaultCard <br>**Payment Result:** Success |  Buy ‘Blue Top’ of the correct 1 qty successfully with the invoice is correct with username and order summary.  |
| order_03    | Test Function (Positive)    |  [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-order_03) <br> [Test Step: Video (Youtube)](https://youtu.be/cAS3CIOwdTk)   |**Order:** <br>- Buy ‘Blue Top’ 1 qty  add product from ‘product card’ in 'Feature items’' section by search product. <br>**User Account:** automatedUser <br>**Paymen Account:** defaultCard <br>**Payment Result:** Success |  Buy ‘Blue Top’ of the correct 1 qty successfully with the invoice is correct with username and order summary.  |
| order_04    | Test Function (Positive)    |  [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-order_04) <br> [Test Step: Video (Youtube)](https://youtu.be/Lnz8vCjGaDM)   |**Order:** <br>- Buy ‘Blue Top’ 3 qty add product from 'View Product' page. <br>- Buy ‘Stylish Dress’ 1 qty  add product from ‘product card’ in 'Feature items' section.<br>**User Account:** automatedUser <br>**Paymen Account:** defaultCard <br>**Payment Result:** Success |  Buy ‘Blue Top’ of the correct 3 qt and 'Stylish Dress' of the correct 1 qty successfully with the invoice is correct with username and order summary.  |
| order_05    | Test Function (Positive)    |  [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-order_05) <br> [Test Step: Video (Youtube)](https://youtu.be/oYjxmQIWWHw)   |**Order:** <br>- Buy ‘Blue Top’ 1 qty add product from ‘product card’ in 'Feature items' section. <br>- Buy ‘Blue Cotton Indie Mickey Dress’ 2 qty add product from 'View Product' page.<br>- Buy ‘Madame Top For Women’ 3 qty add product from 'View Product' page.<br>**User Account:** orderUser <br>**Paymen Account:** orderCard <br>**Payment Result:** Success | Buy ‘Blue Top’ of the correct 1 qty, ‘Blue Cotton Indie Mickey Dress’ of the correct 2 qty, and ‘Madame Top For Women’ of the correct 3 qty successfully with the invoice is correct with username and order summary.  |
| order_06    | Test Function (Positive)    |  [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-order_06) <br> [Test Step: Video (Youtube)](https://youtu.be/_62PmNh_P10)   |**Order:** <br>- Buy ‘Blue Top’ 1 qty  add product from ‘product card’ in 'Feature items' section.  <br>- Add-on ‘Blue Top’ 4 qty add product from 'View Product' page. <br>**User Account:** automatedUser <br>**Paymen Account:** defaultCard <br>**Payment Result:** Success |  Buy ‘Blue Top’ of the correct 5 qty successfully with the invoice is correct with username and order summary. |
| order_07    | Test Function (Positive)    |  [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-order_07) <br> [Test Step: Video (Youtube)](https://youtu.be/przEhye3xFU)   |**Order:** <br>- Buy ‘Blue Top’ 1 qty  add product from ‘product card’ in 'Feature items' section.  <br>- Delete product ‘Blue Top’. <br>**User Account:** - <br>**Paymen Account:** - <br>**Payment Result:** - | Shows ‘Cart is empty’ in ‘Cart’ page. |
| order_08    | Test Function (Positive)    |  [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-order_08) <br> [Test Step: Video (Youtube)](https://youtu.be/vKrZ1Q1668s)   | **Order:** <br>- Buy ‘Blue Top’ 1 qty  add product from ‘product card’ in 'Feature items' section.  <br>- Buy ‘Stylish Dress’ 2 qty add product from 'View Product' page. <br>- Delete product ‘Blue Top’. <br>- Buy ‘Fancy Green Top’ 3 qty add product from 'View Product' page. <br>- Add-on ‘Stylish Dress’ 2 qty add product from 'View Product' page. <br>**User Account:** noCompanyUser <br>**Paymen Account:** noCompanyCard <br>**Payment Result:** Success |  Buy ‘Stylish Dress’ of the correct 4 qty and ‘Fancy Green Top’ of the correct 3 qty successfully with the invoice is correct with username and order summary. |
| order_09 **(Failed Case)**   | Test Function (Negative)    |   [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-order_09) <br> [Test Step: Video (Youtube)](https://youtu.be/rBZOoOHxBJc)  | **Order:** <br>- Buy ‘Blue Top’ 3 qty add product from 'View Product' page. <br>- Buy ‘Stylish Dress’ 1 qty  add product from ‘product card’ in 'Feature items' section.<br>**User Account:** automatedUser <br>**Paymen Account:** defaultCard <br>**Payment Result:** Success |  Buy ‘Blue Top’ of the correct 3 qt and ‘'Stylish Dress’ of the correct 1 qty successfully with the invoice is correct with username and order summary. <br> **Note: This test case is 'Failed' test case. Read test case detial in Test step: Wiki**  |
| order_10 (Failed Case)    | Test Function (Negative)    |  [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-order_10) <br> [Test Step: Video (Youtube)](https://youtu.be/mJfyN1BD81U)   | **Order:** <br>- Buy ‘Blue Top’ 1 qty  add product from ‘product card’ in 'Feature items' section. <br>**User Account:** automatedUser <br>**Paymen Account:** errorCard <br>**Payment Result:** Failed as payment is expired.  | Buy ‘Blue Top’ of the correct 1 qty unsuccessfully because the payment card is already expired. (Runing test year is 2023) <br> **Note: This test case is 'Failed' test case. Read test case detial in Test step: Wiki**  |

## How To Run Test

#### 1. Open spec file `e2eTest_e2eOrder.cy.js` in folder `cypress/e2e/scripts/test_e2e` Set test case in e2eTestCaseArray based on test cases type 'e2eOrder' to loop test all test cases that set in array and save changes.
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/bdd6a0f1-99d4-43e5-a59f-055cc6e9cca7" alt="how-to-run-1" width="800"/>

#### 2. Run command 
<details>
<summary><b>Open Cypress: </b>by 'npx cypress open'. E2E Tesing >> Choose a browser as 'Chrome' >> Select '2e2/scripts/test_e2e' spec 'e2eTest_e2eOrder.cy.js' to run spec >> Waiting for test results.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/3b2fd670-b4cb-429b-bbc7-ca9302042096" alt="how-to-run-2-1" width="800"/>
</details>

<details>
<summary><b>Run test from command: </b>by 'npm run e2eOrder' which set as scripts in file 'package.json' to run test from spec file 'e2eTest_e2eOrder.cy.js' >> Waiting for test results with video recording.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/27d9987c-41cd-4ef1-a692-d02625e302d1" alt="how-to-run-2-2" width="800"/>
</details>

## How To Set Test Case Criteria

After running the spec, the script from file `test_e2eOrder.js` in folder `cypress/support/test_scripts` will get the criteria value from the sheet with the same name as the test case name that is set in `e2eTestCaseArray` in the Excel file name: `testCaseCriteria_e2eOrder.xlsx` in the folder: `cypress/fixtures/testCaseCriteria` and convert the criteria value as an object array to 
- Control actions of each product order which is 'add', 'addOn', and 'delete'. 
- Check the product's detail and the product's total in 'Cart Info table' by using the website product details from file `productsConfig.json` in folder `cypress/fixtures/configJSON`. 
- Do login or signup and check login or signup account details in 'Your delivery address' and 'Your billing address' sections by using user account details from file `userConfig.json` in folder `cypress/fixtures/configJSON``.
- Filled payment form in 'Payment' page by using payment details from file `paymentConfig.json` in folder `cypress/fixtures/configJSON``.

<details>
<summary><b>Scripts: </b>Get test case criteria value and convert the criteria value as an object array with product's detail,the product's total, and user account detail. </summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/95ba2f50-c296-4474-8057-00398b08d699" alt="criterial-1" width="800"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/d6f515c2-ccac-464f-bf58-9be66fc1ae05" alt="criterial-2" width="800"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/29567554-aeda-4f80-9f33-a69db9b917e4" alt="criterial-3" width="800"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/a38011a1-226b-4407-b202-16b539d0b1e6" alt="criterial-4" width="800"/>
</details>

<details>
<summary><b>Config: </b>The website product details from file 'productsConfig.json'</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/2815c16e-a1b3-4641-8c77-2efe302fe803" alt="config-1" width="800"/>
</details>

<details>
<summary><b>Config: </b>User account details from file 'userConfig.json'</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/5872719c-e231-4701-b921-dbcc558800be" alt="config-2" width="800"/>
</details>

<details>
<summary><b>Config: </b>Payment card details from file 'paymentConfig.json'</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/967169ae-7f73-4a53-92c1-66211dd4c5e0" alt="config-2" width="800"/>
</details>


***

### Test Cases Array: Criteria Keys & Sample Values 

* **type:** Test case type which is 'e2eOrder'
* **testCaseName:** Test case name starts with 'order_' (e.g. 'order01')

**e.g.** e2eTestCaseArray = [{ type: 'e2eOrder',    testCaseName: 'order_01' }]

***

### Test Cases Criteria: Criteria Keys & Sample Values 

* **action: (Required)** Action of this product order (e.g. 'add')
  * **add:** Add this product
  * **addOn:** Add-on this 'orderNo' product **[Can't do if hasn't added product yet or product order is 0]**
  * **delete:**  Delete this 'orderNo' product **[Can't do if hasn't added product yet or product order is 0]**
* **orderNo: (Required)** This product order's no (e.g. '1')
  * **For action 'add':** Using as the product order's no.    
  * **For action 'delete' and  'addOn' :** Using to refer which the added product's orderNo to delete or add-on. 
* **loginOrSignup: (Optional)** Do login or signup before or after adding this product. 'userName' after '|' has to have same key as object's key from file 'userConfig.json'
  * **firstLogin|userName:** Login with 'username' details before adding this product (e.g. firstLogin|automatedUser).
  * **firstSignup|userName:** Signup with 'username' details before adding this product (e.g. firstLogin|automatedUser). (e.g. firstSignup|automatedUser)
  * **cartLogin|userName:** Login with 'username' details after adding this product (e.g. firstLogin|automatedUser). (e.g. cartLogin|automatedUser)
  * **cartSignup|userName:** Signup with 'username' details after adding this product (e.g. firstLogin|automatedUser). (e.g. cartSignup|automatedUser)
  * **''** If sets as blank, no login or signup at this order
* **name: (Required)** This product's name has to have same name as product's name from file 'productsConfig.json' . (e.g. 'Blue Top')
* **qty: (Optional)**  For Action 'add' or 'addOn' only. This product's qty to do action 'add' or 'addOn' action. (e.g. '1')
* **orderFromPage: (Optional)**  For Action 'add' or 'addOn' only, add this product from the page name. (e.g. 'homepage')
  * **homepage:** Add this product from visit 'Home' page
  * **products:** Add this product from visit 'Products' page
* **orderFromSection: (Optional)**  For Action 'add' or 'addOn' only, add this order from section in 'orderFromPage' page. (e.g. 'card')
  * **card:**   Add product from the 'Product card' in 'Feature items' section.
  * **category[CategoryName]:**   Add product from the 'Product card' in 'Feature items' section of Category page by clicking sidebar Category >> CategoryName (e.g. 'category[Women|Dress]') 
  * **brands[BrandsName]:**  Add product from the 'Product card' in 'Feature items' section of Brands page by clicking sidebar Brands >>  (e.g. 'brands[Polo]') 
  * **search:**  Only if 'orderFromPage' is 'products', add product from the 'Product card' in Feature items section after search product from search box in 'Products' page.
   * **recommended:**  Only if 'orderFromPage' is 'homepage', add product from the 'product card' in 'Recommended items' section of 'Home' page. 
* **addToCartFrom: (Optional)** For Action 'add' or 'addOn' only, add this product to the cart from 'Product card' in 'Feature items' section. (e.g. 'card') 
  * **card:**  Add this product by clicking the button 'Add To Cart'
  * **viewAdd:** Add this product by clicking the button 'View Detail' from the 'Product card' then click the button 'Add To Cart' on the view product detail page. 
  * **viewCheckAdd:** Add this product by clicking the button 'View Detail' from the 'Product card'. Check product detail first before click the button 'Add To Cart' on the view product detail page. 
  * **recomendedCard:**  Add this product by clicking the button 'Add To Cart' in 'Recommended items' section (Note: Have to seperate key because element of section 'Recommended items' and 'Feature items' is different.) 
* **proceedToCheckoutFrom (Optional) [*]** Do proceed to checkout from (e.g. 'popup') 
  * **popup:** Click ‘View Cart’ from the modal popup that shows after adding the product to checkout the order.
  * **cart:** Click ‘Continue Shopping’ from the modal popup that shows after adding the product to close popup and visit 'Cart' page to checkout the order.
  * **'':** If the last product order sets as blank, scripts will auto do proceed to checkout from visit 'Cart' page
* **orderComment: (Optional)[*]**  Filled order comment in 'Checkout' Page (e.g. 'Test order')
* **paymentDetail: (Optional)[*]** Key of object to get payment details from file `paymentConfig.js` to filled payment form in 'Payment' Page (e.g. 'defaultCard')
* **orderResult: (Optional)[*]** Test result of this test case. (e.g. 'success') 
  * **success:** Do proceed to checkout success with to 'Order Placed' Page
  * **failed-paymentExp:** Failed at 'Payment' Page because the payment card is already expired case.

**[*]** Only at last product order and if has product's order to checkout.



