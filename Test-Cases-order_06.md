## About Test Case
**Test Case:** order_06

**Test Case Type:** Test Function (Positive) 

**Test Case Detail:**  
* **Order: Product 01 (Add)** 
  -  Page: Home page
  -  Section: Feature items
  -  Action: Add from 'product card'
  -  Product: ‘Blue Top’ 1 qty
  -  Login/Signup: Login before adding product.

* **Order: Product 01 (Add-on)** 
  -  Page: Products page
  -  Section: Feature items
  -  Action: Add-on from 'View Product' page
  -  Product: ‘Blue Top’ 4 qty
  -  Login/Signup: -

* **User Account:** automatedUser
* **Paymen Account:** defaultCard
* **Payment Result:** Success

**Expected Result:** Buy ‘Blue Top’ of the correct 5 qty successfully with the invoice is correct with username and order summary.


<details>
<summary><b>Test Case Criteria</b></summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/ed854243-99a5-421a-8bc1-5ed7c56d2293" alt="order_06-test-case" width="1000"/>
</details>


## Test Step

**Test Step Video:** [Youtube](https://youtu.be/_62PmNh_P10)

**Test Step Image:**


<details>
<summary><b>1. Login/Signup Page:</b> Visit 'Signup/Login' page. to login with ‘automatedUser’ and check login success.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/e5952b2b-42ce-44a7-a09a-70d123bb23ac" alt="order_06-01-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/574e54ff-3a6b-4ee0-9936-02cdc4cfea30" alt="order_06-01-02" width="1000"/>
</details>


<details>
<summary><b>2. Add:</b> Visit 'Home' page. Add a product ‘Blue Top’ to 'Cart' by clicking the product card's button 'Add To Cart' in ‘Feature items’ section and click ‘Continue Shopping’ from the modal popup after adding the product.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/c08087ef-7913-459e-90ca-35e5742d678c" alt="order_06-01-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/c600372b-7f92-4404-8f80-4cf5385c411a" alt="order_06-01-02" width="1000"/>
</details>


<details>
<summary><b>3. Shopping Cart Page:</b> Visit ‘Cart’ page after adding the product to checkout the order. Check 'Cart Info' table that adds the product correctly.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/cb6f9282-c501-4a92-aae7-ee8bdf46c2da" alt="order_06-02-00" width="1000"/>
<br><b>Product 01</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/767d3586-a399-40a1-92f6-a5fd1d0a8cae" alt="order_06-03-01-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/25c8e0b8-3dad-478d-b5b8-947701a92275" alt="order_06-03-01-02" width="1000"/>
</details>


<details>
<summary><b>4. View:</b> Visit 'Products' page. View the product’s detail of ‘Blue Top’ by clicking the product card's button 'View Product' in ‘Feature items’ section. </summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/6c189ab5-face-4aad-b28c-e46c3bff361a" alt="order_06-04-01" width="1000"/>
</details>


<details>
<summary><b>5. Add-on:</b> Select product qty as 4 and add a product to 'Cart' by clicking the button 'Add to cart' and click ‘Continue Shopping’ from the modal popup after adding the product.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/45ece67c-f4d1-460e-beae-e331282f818f" alt="order_06-05-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/1c7c3501-cf93-4e01-aebd-54b7493d2565" alt="order_06-05-02" width="1000"/>
</details>


<details>
<summary><b>6. Shopping Cart Page:</b> Visit ‘Cart’ page after adding the product to checkout the order. Check 'Cart Info' table that add-ons the product correctly and click the button 'Proceed to checkout' to checkout the order.</b><br></summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/11fbf8e9-f30a-40c8-bcaf-fecb1e0cb2a2" alt="order_06-06-00" width="1000"/>
<br><b>Product 01</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/03ddd8cf-594e-4101-baa6-9e6404af7b2a" alt="order_06-06-01-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/dd1675cc-84e7-43fc-9528-af6e55f2fd17" alt="order_06-06-01-02" width="1000"/>
</details>


<details>
<summary><b>7. Checkout Page:</b> Check the delivery address's detail and billing address's detail is ‘automatedUser’ information. Check the order's detail and the order's total are correct. Write a comment then click the button 'Pay and Confirm Order' to checkout the order..</summary>
<br><b>Your Delivery Address</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/7daf8ac7-24c2-4de4-aac1-643589789537" alt="order_06-07-01-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/e2bf9cbf-04f0-49a6-a6f8-d774541f8c8b" alt="order_06-07-01-02" width="1000"/>

<br><b>Your Billing Address</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/11079c66-d99f-4b7c-b87c-75179d2b4982" alt="order_06-07-02-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/1e5f1e1b-23fb-456d-8271-115ee953f199" alt="order_06-07-02-02" width="1000"/>

<br><b>Review Your Order: Product 01</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/651d37a1-66f2-438b-b9e0-c22f64b39b56" alt="order_06-07-03-01-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/1e228964-ca8e-415b-a675-d6d6014cc839" alt="order_06-07-03-01-02" width="1000"/>

<br><b>Review Your Order: Total</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/c32d72e4-da5a-4afb-b2a2-78f5cdeaa240" alt="order_06-07-03-total" width="1000"/>

<br><b>Comment</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/fd145097-73f3-4c26-9d4d-7ac6f2e188cf" alt="order_06-07-04" width="1000"/>
</details>


<details>
<summary><b>8. Payment Page:</b> Filled payment detail of ‘defaultCard’ then click 'Place Order' button to checkout the order.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/31440474-1c84-412e-b66e-1571e515e2b8" alt="order_06-08" width="1000"/>
</details>


<details>
<summary><b>9. Order Placed Page:</b> Click the button ‘Download Invoice’ to download the file invoice and check text in the file invoice is correct with username and order summary.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/6209b190-f095-4727-b3d0-579ca851f5c7" alt="order_06-09" width="1000"/>
</details>


