## About Test Case
**Test Case:** order_05

**Test Case Type:** Test Function (Positive) 

**Test Case Detail:**  
* **Order: Product 01 (Add)** 
  -  Page: Page: Home page
  -  Section: Feature items
  -  Action: Add from 'product card'
  -  Product: ‘Blue Top’ 1 qty
  -  Login/Signup: -

* **Order: Product 02 (Add)** 
  -  Page: Products page
  -  Section: Sidebar ‘Category’ click 'Kids > Dress'
  -  Action: Add from 'View Product' page
  -  Product: ‘Blue Cotton Indie Mickey Dress’ 2 qty
  -  Login/Signup: -
  
* **Order: Product 03 (Add)** 
  -  Page: Home page
  -  Section: Sidebar ‘Brands ‘ click ‘Madame’
  -  Action: Add from 'View Product' page
  -  Product: ‘Madame Top For Women 3 qty
  -  Login/Signup: Signup after adding product.

* **User Account:** orderUser
* **Paymen Account:** orderCard
* **Payment Result:** Success

**Expected Result:** Buy ‘Blue Top’ of the correct 1 qty, ‘Blue Cotton Indie Mickey Dress’ of the correct 2 qty, and ‘Madame Top For Women’ of the correct 3 qty successfully with the invoice is correct with username and order summary.


<details>
<summary><b>Test Case Criteria</b></summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/72604160-b9ee-43c9-b4d3-4ce5aaf7bdec" alt="order_05-test-case" width="1000"/>
</details>

## Test Step

**Test Step Video:** [Youtube](https://youtu.be/oYjxmQIWWHw)

**Test Step Image:**


<details>
<summary><b>1. Add:</b> Visit 'Home' page. Add a product ‘Blue Top’ to 'Cart' by clicking the product card's button 'Add To Cart' in ‘Feature items’ section and click ‘Continue Shopping’ from the modal popup after adding the product.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/ec64fe53-f76a-4b59-bbbf-f413792cedf7" alt="order_05-01-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/e1a8e1ae-5d02-4229-930a-39aaa49a31e6" alt="order_05-01-02" width="1000"/>
</details>

<details>
<summary><b>2. Shopping Cart Page:</b> Visit ‘Cart’ page after adding the product to checkout the order. Check 'Cart Info' table that adds the 1st product correctly.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/61fd8c06-526d-4f70-8458-06f1a4bdf7ec" alt="order_05-02-00" width="1000"/>
<br><b>Product 01</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/0e047fae-715a-4015-98b9-6c63065a1897" alt="order_05-02-01-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/3a5c3610-0ce2-47cc-bb15-22a5e0df8192" alt="order_05-02-01-02" width="1000"/>
</details>


<details>
<summary><b>3. Visit:</b> Visit 'Products' page. Click the sidebar category ‘Kids > Dress’ to go to Category page. </summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/cba8ec4e-a581-4af9-8f5e-b9712ff0b7f8" alt="order_05-03-01" width="1000"/>
</details>


<details>
<summary><b>4. View:</b> View the product’s detail of ‘Blue Cotton Indie Mickey Dress’ by clicking the product card's button 'View Product' in ‘Feature items’ section.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/1bf8aaea-1914-4005-a5ee-37870beecb83" alt="order_05-04-01" width="1000"/>
</details>


<details>
<summary><b>5. Add:</b> Select product qty as 2 and add a product to 'Cart' by clicking the button 'Add to cart' and click ‘Continue Shopping’ from the modal popup after adding the product.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/7ba65d74-ebb0-4067-8b99-f5eadd658af7" alt="order_05-05-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/8da0326f-e14d-4288-b66a-d61f61475343" alt="order_05-05-02" width="1000"/>
</details>


<details>
<summary><b>6. Shopping Cart Page:</b> Visit ‘Cart’ page after adding the product to checkout the order. Check 'Cart Info' table that adds the 2nd product correctly.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/8a17e7bd-b09f-494a-a9eb-75b7653aabd0" alt="order_05-06-01-00" width="1000"/>
<br><b>Product 01</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/51abc3f0-91d5-4f60-a691-f88e134cf2a9" alt="order_05-06-01-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/5dc234d0-8bbc-4785-b99e-20c9582280af" alt="order_05-06-01-02" width="1000"/>
<br><b>Product 02</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/a69c65e7-0dc4-49a5-8356-f75ecbfc409f" alt="order_05-06-02-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/a3733e46-faa9-4191-b615-c2dea3f3eda2" alt="order_05-06-02-02" width="1000"/>
</details>


<details>
<summary><b>7. Visit:</b> Visit 'Home' page. Click the sidebar brands ‘Madame’ to go to the Brands page. </summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/e9bb4108-a17e-453e-81a8-e51b8e9326d4" alt="order_05-07-01" width="1000"/>
</details>


<details>
<summary><b>8. View:</b> View the product’s detail of ‘Madame Top For Women’ by clicking the product card's button 'View Product' in ‘Feature items’ section.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/970af293-8ed4-4593-aac9-3c3a5d726aa3" alt="order_05-08-01" width="1000"/>
</details>


<details>
<summary><b>9. Add:</b> Check product details. Select product qty as 3 and add a product to 'Cart' by clicking the button 'Add to cart' and click ‘View Cart’ from the modal popup after adding the product to checkout the order.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/acf2c306-2f86-4df3-b06f-222872cedde0" alt="order_05-09-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/e3875c29-e3aa-4322-a1b4-312f40f242fb" alt="order_05-09-02" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/3e8bd2fd-a6b3-404a-ad56-d52f9fd21d18" alt="order_05-09-03" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/4cfca818-ab52-490a-b8e9-53e02ac54274" alt="order_05-09-04" width="1000"/>
</details>


<details>
<summary><b>10. Shopping Cart Page:</b> Check 'Cart Info' table that adds the 3th product correctly and click the button 'Proceed to checkout' to checkout the order.</summary>
<br><b>Product 01</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/5ba0c728-abcf-4d36-9559-5e6d78ca6449" alt="order_05-10-01-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/cb29b585-42d7-4abf-a3cc-a8a4e7210e3f" alt="order_05-10-01-02" width="1000"/>
<br><b>Product 02</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/413ae1d0-dcb6-4989-8bf2-eaae2959686c" alt="order_05-10-02-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/866f65f6-0a83-4d50-8799-9db3d11dc347" alt="order_05-10-02-02" width="1000"/>
<br><b>Product 03</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/b6f3124f-cb9c-4309-80a2-703049059942" alt="order_05-10-03-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/acb2716e-10d5-45bd-b37a-049deff20b3f" alt="order_05-10-03-02" width="1000"/>
</details>


<details>
<summary><b>11. Login/Signup Page:</b> Login/Signup Page:</b> Click ‘Register/Login’ from the modal popup to signup with ‘orderUser’ account details. Check signup and login success.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/f858a71d-8d44-4faf-83dd-75af39afd19e" alt="order_05-11-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/8ec5e6fb-1ce2-4fbc-a433-14ce48e19da2" alt="order_05-11-02" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/3f1e3f00-b50d-4ff6-ae5c-927ee9349e82" alt="order_05-11-03" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/6f546dba-261a-4825-92ab-0fd898284dd1" alt="order_05-11-04" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/818a3039-1baf-4e3b-b630-9486d4da9da4" alt="order_05-11-05" width="1000"/>
</details>


<details>
<summary><b>12. Shopping Cart Page:</b> Visit ‘Cart’ page. Check 'Cart Info' table again after login and click the button 'Proceed to checkout' to checkout the order.</summary>
<br><b>Product 01</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/117c51b4-c6ad-4aab-b95f-a3c483ed7763" alt="order_05-12-01-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/baee66f3-b415-45fa-9e96-a30cb9c405a9" alt="order_05-12-01-02" width="1000"/>
<br><b>Product 02</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/d4617114-b090-4c07-b93d-63c4242a4cd9" alt="order_05-12-02-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/9e48d206-0bc9-458d-a051-9f34c6ff1417" alt="order_05-12-02-02" width="1000"/>
<br><b>Product 03</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/346760d3-69d7-4553-8128-9c62dc3eb7a8" alt="order_05-12-03-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/050fb231-e8b3-4097-b7aa-d2b432d6fa66" alt="order_05-12-03-02" width="1000"/>
</details>


<details>
<summary><b>13. Checkout Page:</b> Check the delivery address's detail and billing address's detail is ‘orderUser’ information. Check the order's detail and the order's total are correct. Write a comment then click the button 'Pay and Confirm Order' to checkout the order.</summary>
<br><b>Your Delivery Address</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/b0fdfcab-b772-458b-b7d1-b2abdba1aa10" alt="order_05-13-01-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/d07c31bd-369a-43ff-a169-a969330ffece" alt="order_05-13-01-02" width="1000"/>

<br><b>Your Billing Address</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/da4879d3-16c5-4d63-9ed2-5be20292604c" alt="order_05-13-02-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/30ceee18-539b-4e55-8a75-4d8892fb2307" alt="order_05-13-02-02" width="1000"/>

<br><b>Review Your Order: Product 01</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/4cc596cb-c7a3-46d4-8336-2634dc34e159" alt="order_05-13-03-01-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/c5ffa4cc-50de-43b0-bbbf-af4970286312" alt="order_05-13-03-01-02" width="1000"/>

<br><b>Review Your Order: Product 02</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/85e762f2-71db-4fc1-916e-5d2008e8cfcf" alt="order_05-13-03-02-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/d2cf767b-ab24-483e-b38a-19d340c27339" alt="order_05-13-03-02-02" width="1000"/>

<br><b>Review Your Order: Product 03</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/391bf7b9-3c0f-45f6-8e32-13a6dccaa581" alt="order_05-13-03-03-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/a7dbd1fd-1423-46f9-9b16-979eacadeb9a" alt="order_05-13-03-03-02" width="1000"/>

<br><b>Review Your Order: Total</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/41bc56bc-ede0-488a-a052-910dae172f18" alt="order_05-13-03-total" width="1000"/>

<br><b>Comment</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/8465c3bb-4b3d-49ea-bbfd-b385635cff2a" alt="order_05-13-04" width="1000"/>
</details>


<details>
<summary><b>14. Payment Page:</b>  Filled payment detail of ‘orderCard’ then click 'Place Order' button to checkout the order.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/8d6a8b58-9e0f-4074-9fb3-5d0563107ab3" alt="order_05-14" width="1000"/>
</details>


<details>
<summary><b>15. Order Placed Page:</b> Click the button ‘Download Invoice’ to download the file invoice and check text in the file invoice is correct with username and order summary.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/45bf8691-c4c5-4f42-9a67-63888f0bc689" alt="order_05-15" width="1000"/>
</details>


<details>
<summary><b>16. Delete:</b> Delete ‘orderUser’ account by clicking ‘Delete Account’ in the menu header. Check delete account success.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/fb3aa419-c0c5-4e87-87d4-e8e9e4c1a35b" alt="order_05-16-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/5dd669be-94a6-4dc4-8d5d-c1439f9fac42" alt="order_05-16-02" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/8d260ab0-ce6e-4541-8645-6a7f359c969b" alt="order_05-16-03" width="1000"/>
</details>



