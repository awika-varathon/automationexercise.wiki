Create order_03 page

## About Test Case
**Test Case:** order_03

**Test Case Type:** Test Function (Positive) 

**Test Case Detail:**  
* **Order:** 
  -  Page: Products page
  -  Section: Search >> Feature items
  -  Action: Add from 'product card'
  -  Product: ‘Blue Top’ 1 qty
  -  Login/Signup: Login after adding product
* **User Account:** automatedUser
* **Payment Account:** defaultCard
* **Payment Result:** Success

**Expected Result:** Buy ‘Blue Top’ of the correct 1 qty successfully with the invoice is correct with username and order summary.

<details>
<summary><b>Test Case Criteria</b></summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/2197c5d8-2e89-49a7-8d5d-ceb89814aac2" alt="order_03-test-case" width="1000"/>
</details>

## Test Step

**Test Step Video:** [Youtube](https://youtu.be/cAS3CIOwdTk)

**Test Step Image:**

<details>
<summary><b>1. Search:</b> Visit 'Products' page. Search the product in the search box by the product’s name ‘Blue Top’.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/7a34ae64-0b7c-42fc-bf43-a0e4f0aca027" alt="order_03-01-01" width="1000"/>
</details>

<details>
<summary><b>2. Add:</b> Add a product ‘Blue Top’ to 'Cart' by clicking the product card's button 'Add To Cart' in ‘Feature items’ section and click ‘View Cart’ from the modal popup after adding the product to checkout the order.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/093e0d74-b0fd-40d8-a9a9-b8bbf14081c3" alt="order_03-02-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/8665d621-28da-4d96-aacd-9a689bac1de9" alt="order_03-02-02" width="1000"/>
</details>

<details>
<summary><b>3. Shopping Cart Page:</b> Check 'Cart Info' table that adds the product correctly and click the button 'Proceed to checkout' to checkout the order.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/54cea1b3-bcb1-4074-9f20-293a39f6f6d5" alt="order_03-03-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/2886ddd1-bb16-478d-acf0-e3fe8e940aae" alt="order_03-04-02" width="1000"/>
</details>

<details>
<summary><b>4. Login/Signup Page:</b> Click ‘Register/Login’ from the modal popup to login with ‘automatedUser’ and check login success. </summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/5af5b7ff-80f6-4091-936e-b7e147feaee9" alt="order_03-04-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/b0ad86de-066b-4f85-a7ba-c3cdffa36357" alt="order_03-04-02" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/6239a442-a99b-44ab-863b-280be1840316" alt="order_03-04-03" width="1000"/>
</details>

<details>
<summary><b>5. Shopping Cart Page:</b> Visit ‘Cart’ page. Check 'Cart Info' table again after login and click the button 'Proceed to checkout' to checkout the order.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/90256151-527a-4340-bef2-d25e5a5ca02a" alt="order_03-05-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/fe7352c3-70d1-464d-b121-228cb04eebd0" alt="order_03-05-02" width="1000"/>
</details>

<details>
<summary><b>6. Checkout Page:</b> Check the delivery address's detail and billing address's detail is ‘automatedUser’ information. Check the order's detail and the order's total are correct. Write a comment then click the button 'Pay and Confirm Order' to checkout the order.</summary>
<br><b>Your Delivery Address</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/f6bbf4ea-ee62-4143-a31f-76460fb77c3e" alt="order_03-06-01-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/7502d7fb-f9c6-405e-b284-af787af0ffcb" alt="order_03-06-01-02" width="1000"/>

<br><b>Your Billing Address</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/0e688e22-e00f-4733-8106-d5683e8be423" alt="order_03-06-02-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/36915c78-27ab-4691-a51c-abae2dad6bc7" alt="order_03-06-02-02" width="1000"/>

<br><b>Review Your Order: Order 01</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/06e8f4f4-6190-4142-8fb9-aa9517e1105c" alt="order_03-06-03-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/0e1cc4fa-be69-4b9d-bb1e-d06ae75aea91" alt="order_03-06-03-02" width="1000"/>

<br><b>Review Your Order: Total</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/26fd493b-3471-4499-9b28-776140159159" alt="order_03-06-03-total" width="1000"/>

<br><b>Comment</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/cdc117c6-ed8d-456a-a4c7-a56c4d3eb2e7" alt="order_03-06-04" width="1000"/>
</details>

<details>
<summary><b>7. Payment Page:</b> Filled payment detail of ‘defaultCard’ then click 'Place Order' button to checkout the order.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/9bb0c5c0-4e71-4e7d-9639-c6858fc2174e" alt="order_03-07" width="1000"/>
</details>

<details>
<summary><b>8. Order Placed Page:</b> Click the button ‘Download Invoice’ to download the file invoice and check text in the file invoice is correct with username and order summary.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/603e22d1-0d8d-4c06-a7dd-6000bdbb0d1d" alt="order_03-08" width="1000"/>
</details>


