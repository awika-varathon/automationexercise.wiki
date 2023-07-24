Create order_04 page

## About Test Case
**Test Case:** order_04

**Test Case Type:** Test Function (Positive) 

**Test Case Detail:**  
* **Order: 01** 
  -  Page: Products page
  -  Section: Sidebar 'Brands' click 'Polo'
  -  Action: Add from 'View Product' page
  -  Product: ‘Blue Top’ 3 qty
  -  Login/Signup: Login after adding product

* **Order: 02** 
  -  Page: Home page
  -  Section: Sidebar 'Category' click 'Women > Dress'
  -  Action: Add from 'product card'
  -  Product: ‘Stylish Dress’ 1 qty
  -  Login/Signup: -

* **User Account:** automatedUser
* **Paymen Account:** defaultCard
* **Payment Result:** Success

**Expected Result:** Buy ‘Blue Top’ of the correct 3 qty and ‘'Stylish Dress’ of the correct 1 qty successfully with the invoice is correct with username and order summary.


<details>
<summary><b>Test Case Criteria</b></summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/3a09681b-5711-4566-8f98-b3188765872f" alt="order_04-test-case" width="1000"/>
</details>

## Test Step

**Test Step Video:** [Youtube](https://youtu.be/Lnz8vCjGaDM)

**Test Step Image:**

<details>
<summary><b>1. Visit:</b> Visit 'Products' page. Click the sidebar brands ‘Polo’ to go to the Brands page. </summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/2767ca45-b24c-4454-88b8-681b7ee80e6d" alt="order_04-01-01" width="1000"/>
</details>

<details>
<summary><b>2. View:</b> View the product’s detail of ‘Blue Top’ by clicking the product card's button 'View Product' in ‘Feature items’ section.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/b50b5761-5cf4-4144-aedd-5b65a1a74265" alt="order_04-02-01" width="1000"/>
</details>

<details>
<summary><b>3. Add:</b> Check product details. Select product qty and add a product to 'Cart' by clicking the button 'Add to cart' and click ‘Continue Shopping’ from the modal popup after adding the product.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/86ab7d7e-bf46-4593-aa6c-a2bc04ba3fb0" alt="order_04-03-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/90a1e4c2-4838-48d1-82cb-d6bd9c589d44" alt="order_04-03-02" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/08cfea08-9521-4e1c-8699-910183595d25" alt="order_04-03-03" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/b501c9e2-85eb-4b81-97da-8a6b94395a96" alt="order_04-03-04" width="1000"/>
</details>

<details>
<summary><b>4. Shopping Cart Page:</b> Visit ‘Cart’ page after adding the product to checkout the order. Check 'Cart Info' table that adds the 1st product correctly and click the button 'Proceed to checkout' to checkout the order.</summary>
<br><b>Order 01</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/b23111f8-791a-47d4-b5c8-2a992c8359af" alt="order_04-04-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/8d2ea8fc-3f55-4e38-b4e9-30aab778660b" alt="order_04-04-02" width="1000"/>
</details>
<details>

<summary><b>5. Login/Signup Page:</b> Click ‘Register/Login’ from the modal popup to login with ‘automatedUser’ and check login success. </summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/bec8ee5e-efb9-4a9b-bf82-06ba94bc3563" alt="order_04-05-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/1a539d3a-9e71-43a0-9a91-4717e9343565" alt="order_04-05-02" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/4fdd3dbf-d51b-466b-a4ed-f03169a84d54" alt="order_04-05-03" width="1000"/>
</details>

<details>
<summary><b>6. Shopping Cart Page:</b> Visit ‘Cart’ page. Check 'Cart Info' table again after login and click the button 'Proceed to checkout' to checkout the order.</summary>
<br><b>Order 01</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/b1b15e3b-c293-4d81-8724-ff0ea241eebc" alt="order_04-06-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/52bf8f2f-67e4-4991-98c7-01ea29b17a2d" alt="order_04-06-02" width="1000"/>
</details> 

<details>
<summary><b>7. Visit:</b> Visit 'Home' page. Click the sidebar category ‘Women > Dress’ to go to Category page. </summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/7f43bf7e-d380-4f6a-a7b1-f3e77a6c481e" alt="order_04-07-01" width="1000"/>
</details>

<details>
<summary><b>8. Add:</b> Add a product ‘Stylish Dress’ to 'Cart' by clicking the product card's button 'Add To Cart' in ‘Feature items’ section and click ‘View Cart’ from the modal popup after adding the product to checkout the order.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/9a358a33-6849-42cc-972f-22bb41914203" alt="order_04-08-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/2c815d18-2fe6-4457-bae2-0cd2e3cb5597" alt="order_04-08-02" width="1000"/>
</details>

<details>
<summary><b>9. Shopping Cart Page:</b> Check 'Cart Info' table that adds the 2nd product correctly and click the button 'Proceed to checkout' to checkout the order.</summary>
<br><b>Order 01</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/24f5fbc2-ffa5-435b-8493-c5e4b8c2f441" alt="order_04-09-01-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/f5e20a79-fde7-405d-9f11-5cbd64f52627" alt="order_04-09-01-02" width="1000"/>
<br><b>Order 02</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/6e6b07bd-7b97-4601-86d5-811ac64321f4" alt="order_04-09-02-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/884fd07e-2010-4187-81f0-9d594a06fbce" alt="order_04-09-02-02" width="1000"/>
</details>

<details>
<summary><b>10. Checkout Page:</b> Check the delivery address's detail and billing address's detail is ‘automatedUser’ information. Check the order's detail and the order's total are correct. Write a comment then click the button 'Pay and Confirm Order' to checkout the order.</summary>
<br><b>Your Delivery Address</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/70b1d267-2a4f-47d2-bb43-e4cda3f0a40f" alt="order_04-10-01-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/eb948057-32de-4db4-9545-3cdc3b5aba70" alt="order_04-10-01-02" width="1000"/>

<br><b>Your Billing Address</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/60a0eeb5-ac5c-4ecd-9918-b95207d40836" alt="order_04-10-02-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/4460ebdc-546b-4d74-8150-f044f0562632" alt="order_04-10-02-02" width="1000"/>

<br><b>Review Your Order: Order 01</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/c0c636ec-ef80-4fdb-ad86-847910eda42d" alt="order_04-10-03-01-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/cf172b2c-1ef2-4e5d-80d6-4dacae632a8e" alt="order_04-10-03-01-02" width="1000"/>

<br><b>Review Your Order: Order 02</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/b9e0f007-f83d-49d2-af3a-f1c4782898d0" alt="order_04-10-03-02-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/3378ef26-5f03-4efc-9f91-051ca497f903" alt="order_04-10-03-02-02" width="1000"/>

<br><b>Review Your Order: Total</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/8937520e-be50-4ac2-80d4-014cb60c2c41" alt="order_04-10-03-total" width="1000"/>

<br><b>Comment</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/c497ebb9-685d-4b17-b3a4-5f2866daee61" alt="order_04-10-04" width="1000"/>
</details>

<details>
<summary><b>11. Payment Page:</b> Filled payment detail of ‘defaultCard’ then click 'Place Order' button to checkout the order.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/4070d4d3-705b-4d1e-b90a-4a10332056d8" alt="order_04-11" width="1000"/>
</details>

<details>
<summary><b>12. Order Placed Page:</b> Click the button ‘Download Invoice’ to download the file invoice and check text in the file invoice is correct with username and order summary.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/8b04718b-b707-4d8a-8878-8101e93c6849" alt="order_04-12" width="1000"/>
</details>
