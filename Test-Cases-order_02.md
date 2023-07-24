## About Test Case
**Test Case:** order_02

**Test Case Type:** Test Function (Positive) 

**Test Case Detail:**  
* **Order: Product 01 (Add)** 
  -  Page: Products page
  -  Section: Recommended items
  -  Action: Add from 'product card'
  -  Product: ‘Blue Top’ 1 qty
  -  Login/Signup: Login before adding product.
* **User Account:** automatedUser
* **Paymen Account:** defaultCard
* **Payment Result:** Success

**Expected Result:** Buy ‘Blue Top’ of the correct 1 qty successfully with the invoice is correct with username and order summary.


<details>
<summary><b>Test Case Criteria</b></summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/243ec226-1089-451a-a604-1ef8aa3f3aea" alt="order_02-test-case" width="1000"/>
</details>

## Test Step

**Test Step Video:** [Youtube](https://youtu.be/og8m_OhhtKA)

**Test Step Image:**

<details>
<summary><b>1. Login/Signup Page:</b> Visit 'Signup/Login' page. to login with ‘automatedUser’ and check login success. </summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/bc728028-c9e9-4690-83f1-00e8024921a2" alt="order_02-01-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/92597a8b-0063-4557-9044-d5b60c5eef6a" alt="order_02-01-02" width="1000"/>
</details>

<details>
<summary><b>2. Add:</b> Visit 'Home' page. Add a product ‘Blue Top’ to 'Cart' by clicking the product card's button 'Add To Cart' in ‘Recommended items’ section and click ‘View Cart’ from the modal popup after adding the product to checkout the order.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/4c6535b1-a1bf-4386-bfe3-d2713b83155d" alt="order_02-02-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/2cd91ae6-411b-4c0c-a563-58a41057c66c" alt="order_02-02-02" width="1000"/>
</details>

<details>
<summary><b>3. Shopping Cart Page:</b> Check 'Cart Info' table that adds the product correctly and click the button 'Proceed to checkout' to checkout the order.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/556c3a53-701f-4162-b5da-a914d71524e5" alt="order_03-03-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/c995f4e3-98dc-455a-8be2-e9c83be690b9" alt="order_03-03-02" width="1000"/>
</details>


<details>
<summary><b>4. Checkout Page:</b> Check the delivery address's detail and billing address's detail is ‘automatedUser’ information. Check the order's detail and the order's total are correct. Write a comment then click the button 'Pay and Confirm Order' to checkout the order.</summary>
<br><b>Your Delivery Address</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/4a50ccee-bae2-414f-b8a3-836a27f2c8d6" alt="order_03-04-01-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/51136e77-c83c-4c64-bd99-e182d6b0c4c7" alt="order_03-04-01-02" width="1000"/>

<br><b>Your Billing Address</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/080ff54e-48ad-4ead-96d8-464f9e326f39" alt="order_03-04-02-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/f5004d74-1b5c-493e-9aa5-c67c4be6d446" alt="order_03-04-02-02" width="1000"/>

<br><b>Review Your Order: Product 01</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/5bf7ac61-379a-4785-9c8b-84e3574665ff" alt="order_03-04-03-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/81337ce7-ddb3-477e-8e3c-7fe4610fe72c" alt="order_03-04-03-02" width="1000"/>

<br><b>Review Your Order: Total</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/8ca9341a-e57d-4a24-a0c6-50cb237403f0" alt="order_03-04-03-total" width="1000"/>

<br><b>Comment</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/d6f6ab37-03ab-43cf-a3a2-a9dd35d5f50f" alt="order_03-04-04" width="1000"/>
</details>

<details>
<summary><b>5. Payment Page:</b> Filled payment detail of ‘defaultCard’ then click 'Place Order' button to checkout the order.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/6c3de325-32ab-4cec-8df7-1decc07c00d4" alt="order_03-05" width="1000"/>
</details>

<details>
<summary><b>6. Order Placed Page:</b> Click the button ‘Download Invoice’ to download the file invoice and check text in the file invoice is correct with username and order summary.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/03408c44-d1f8-4383-8b46-2ff0ec43be76" alt="order_03-06" width="1000"/>
</details>
