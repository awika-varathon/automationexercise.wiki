## About Test Case
**Test Case:** order_10 (Failed Case)

**Test Case Type:** Test Function (Negitive) 

**Test Case Detail:**  
* **Order: Product 01 (Add)** 
  -  Page: Home page
  -  Section: Feature items
  -  Action: Add from 'product card'
  -  Product: ‘Blue Top’ 1 qty
  -  Login/Signup: Login after adding product
* **User Account:** automatedUser
* **Payment Account:** errorCard
* **Payment Result:** Failed as payment card is expired.

**Expected Result:** Buy ‘Blue Top’ of the correct 1 qty unsuccessfully because the payment card is already expired. (Runing test year is 2023) 

**Note:** Returns ‘Failed’ as the website isn’t checking payment card's expired month/year.

<details>
<summary><b>Test Case Criteria</b></summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/f9f27b53-a3cd-4d14-a7d7-077cf9fbdfab" alt="order_10-test-case" width="1000"/>
</details>

## Test Step

**Test Step Video:** [Youtube](https://youtu.be/mJfyN1BD81U)

**Test Step Image:**
<details>
<summary><b>1. Add:</b> Visit 'Products' page. Add a product ‘Blue Top’ to 'Cart' by clicking the product card's button 'Add To Cart' in ‘Feature items’ section and click ‘View Cart’ from the modal popup after adding the product to checkout the order.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/77f84b7a-179e-4a34-aa2f-05201fa0ad44" alt="order_10-01-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/445f7d99-79cd-4794-bf63-5b043402d089" alt="order_10-01-02" width="1000"/>
</details>

<details>
<summary><b>2. Shopping Cart Page:</b> Check 'Cart Info' table that adds the product correctly and click the button 'Proceed to checkout' to checkout the order.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/4548a686-13dd-4c63-97b5-9a2ce818eacc" alt="order_10-02-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/5e8282bd-fb42-41f8-a466-3663ca7d2318" alt="order_10-02-02" width="1000"/>
</details>

<details>
<summary><b>3. Login/Signup Page:</b> Click ‘Register/Login’ from the modal popup to login with ‘automatedUser’ and check login success. </summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/144a1006-3601-42f6-b6f8-a4e43c0cadc6" alt="order_10-03-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/55cef7a1-66a5-4eef-8693-1e2630dc77e5" alt="order_10-03-02" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/a2aca6fe-4950-4f21-923f-42fb1701450b" alt="order_10-03-03" width="1000"/>
</details>

<details>
<summary><b>4. Shopping Cart Page:</b> Visit ‘Cart’ page. Check 'Cart Info' table again after login and click the button 'Proceed to checkout' to checkout the order.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/53d08f13-f585-4407-9507-056429ee6b76" alt="order_10-04-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/7d35736e-51dc-4973-a877-ec867b87ddb3" alt="order_10-04-02" width="1000"/>
</details>

<details>
<summary><b>5. Checkout Page:</b> Check the delivery address's detail and billing address's detail is ‘automatedUser’ information. Check the order's detail and the order's total are correct. Write a comment then click the button 'Pay and Confirm Order' to checkout the order.</summary>
<br><b>Your Delivery Address</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/f6753d29-3b99-4579-9a60-72e014e51295" alt="order_10-05-01-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/d2cecedf-59a6-40e7-8406-3068ae29841a" alt="order_10-05-01-02" width="1000"/>

<br><b>Your Billing Address</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/25b7abde-aab6-4ecf-a271-231454952a97" alt="order_10-05-02-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/cf65cfde-1dc6-4544-aeac-ae76f0b69fa1" alt="order_10-05-02-02" width="1000"/>

<br><b>Review Your Order: Product 01</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/1911de8f-0c65-4825-a2cb-fc063aaba2c6" alt="order_10-05-03-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/87054504-5096-4a5a-8981-63de77057194" alt="order_10-05-03-02" width="1000"/>

<br><b>Review Your Order: Total</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/a4c5d2ea-ff69-45b8-958f-e64d2f3140ba" alt="order_10-05-03-total" width="1000"/>

<br><b>Comment</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/a9c8b105-01a1-4394-87d3-95dbab940bcb" alt="order_10-05-04" width="1000"/>
</details>

<details>
<summary><b>6. Payment Page:</b> Filled payment detail of ‘errorCard’ then click 'Place Order' button to checkout the order.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/c08005bf-892f-4cd6-b517-34612e7105b8" alt="order_10-06" width="1000"/>
</details>

<details>
<summary><b>7. Order Placed Page:</b> Shouldn’t go to ‘Order Placed’ page because the payment card is already expired. (Runing test year is 2023) But the test script returns ‘Failed’ as the website isn’t check this case.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/8f1dcd47-d85c-4ad7-a3a4-4177b2c6295f" alt="order_10-07" width="1000"/>
</details>

