## About Test Case
**Test Case:** order_01

**Test Case Type:** Test Function (Positive) 

**Test Case Detail:**  
* **Order: Product 01 (Add)** 
  -  Page: Home page
  -  Section: Feature items
  -  Action: Add from 'product card'
  -  Product: ‘Blue Top’ 1 qty
  -  Login/Signup: Login after adding product
* **User Account:** automatedUser
* **Payment Account:** defaultCard
* **Payment Result:** Success

**Expected Result:** Buy ‘Blue Top’ of the correct 1 qty successfully with the invoice is correct with username and order summary.

<details>
<summary><b>Test Case Criteria</b></summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/2cd38580-2db5-4a40-a506-e1510735f447" alt="order_01-test-case" width="1000"/>
</details>

## Test Step

**Test Step Video:** [Youtube](https://youtu.be/72DwI2cRYHk)

**Test Step Image:**
<details>
<summary><b>1. Add:</b> Visit 'Products' page. Add a product ‘Blue Top’ to 'Cart' by clicking the product card's button 'Add To Cart' in ‘Feature items’ section and click ‘View Cart’ from the modal popup after adding the product to checkout the order.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/ccd71989-a969-4146-93a0-1b556e1332ef" alt="order_01-01-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/6a028590-5f54-40a2-8613-6c9015957bcf" alt="order_01-01-02" width="1000"/>
</details>

<details>
<summary><b>2. Shopping Cart Page:</b> Check 'Cart Info' table that adds the product correctly and click the button 'Proceed to checkout' to checkout the order.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/38a67b80-b963-4335-ab46-51ea1c7baa7d" alt="order_01-02-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/e1cd44dd-5dcc-4d97-8630-afc1bedceb29" alt="order_01-02-02" width="1000"/>
</details>

<details>
<summary><b>3. Login/Signup Page:</b> Click ‘Register/Login’ from the modal popup to login with ‘automatedUser’ and check login success. </summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/451b6f8f-8dec-4ccc-9e2f-1315ca5c7930" alt="order_01-03-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/85a0cf24-a819-40c3-977a-a003698741c8" alt="order_01-03-02" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/7eee379d-be22-4f59-b4b2-c782321d7609" alt="order_01-03-03" width="1000"/>
</details>

<details>
<summary><b>4. Shopping Cart Page:</b> Visit ‘Cart’ page. Check 'Cart Info' table again after login and click the button 'Proceed to checkout' to checkout the order.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/2c439676-c04e-44a0-9431-4c10c7433bef" alt="order_01-04-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/8bfac62a-6a96-421b-8c3f-2bcf659bdb96" alt="order_01-04-02" width="1000"/>
</details>

<details>
<summary><b>5. Checkout Page:</b> Check the delivery address's detail and billing address's detail is ‘automatedUser’ information. Check the order's detail and the order's total are correct. Write a comment then click the button 'Pay and Confirm Order' to checkout the order.</summary>
<br><b>Your Delivery Address</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/fdc3df9d-889a-4b77-92fa-dd5f01642ebe" alt="order_01-05-01-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/0b0fd863-7c2a-4e19-8ccd-e475050c285d" alt="order_01-05-01-02" width="1000"/>

<br><b>Your Billing Address</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/c65ff5dc-b155-4c53-8e3d-c3b170993e59" alt="order_01-05-02-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/29f59520-8884-4d60-a9f9-b7ae4252783a" alt="order_01-05-02-02" width="1000"/>

<br><b>Review Your Order: Product 01</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/734736c3-9165-4f4b-bc7d-0948c13ca7ce" alt="order_01-05-03-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/e386ea15-87b5-433e-9454-0abd5fc55c3b" alt="order_01-05-03-02" width="1000"/>

<br><b>Review Your Order: Total</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/6ba549e6-ce82-4191-b97d-2f303012da43" alt="order_01-05-03-total" width="1000"/>

<br><b>Comment</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/880308db-c679-4a2b-abf5-cc17fee8cfc5" alt="order_01-05-04" width="1000"/>
</details>

<details>
<summary><b>6. Payment Page:</b> Filled payment detail of ‘defaultCard’ then click 'Place Order' button to checkout the order.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/a3edaa46-0132-4ff3-99bb-e4281b36eaaa" alt="order_01-06" width="1000"/>
</details>

<details>
<summary><b>7. Order Placed Page:</b> Click the button ‘Download Invoice’ to download the file invoice and check text in the file invoice is correct with username and order summary.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/75b76ea9-6b37-4e53-86b7-1901eb3a0157" alt="order_01-07" width="1000"/>
</details>

