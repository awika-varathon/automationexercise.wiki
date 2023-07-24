## About Test Case
**Test Case:** order_09 **(Failed Case)**

**Test Case Type:** Test Function (Positive) 

**Test Case Detail:**  
* **Order: Product 01 (Add)** 
  -  Page: Products page
  -  Section: Sidebar 'Brands' click 'Polo'
  -  Action: Add from 'View Product' page
  -  Product: ‘Blue Top’ 3 qty
  -  Login/Signup: -

* **Order: Product 02 (Add)** 
  -  Page: Home page
  -  Section: Sidebar 'Category' click 'Women > Dress'
  -  Action: Add from 'product card'
  -  Product: ‘Stylish Dress’ 1 qty
  -  Login/Signup: Login before adding product.

* **User Account:** automatedUser
* **Paymen Account:** defaultCard
* **Payment Result:** Success

**Expected Result:** Buy ‘Blue Top’ of the correct 3 qty and ‘Stylish Dress’ of the correct 1 qty successfully with the invoice is correct with username and order summary.

**Note:** When already adding products, if doing login or signup and not visiting 'Shopping Cart' page after that, when adding the next product, this product will be the 1st row in the ‘Cart Info’ table instead of after the orders before which test scripts always check product's order should sorting by order of adding product.
 
**Note 2:** When doing the manual test if visiting 'Shopping Cart' page after login or signup won't have the products' order error. Can run test this test case by uncommenting the test script line 104-109 in file `test_e2eOrder.js` in the folder `cypress/support/test_scripts` to visiting 'Shopping Cart' page after login or signup before adds a product, result of this test case will be 'succuss'.

<details>
<summary><b>Uncommented Test Case Script</b></summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/92dadcb1-2169-4acd-9a4a-e98b579b0780" alt="order_09-test-script" width="1000"/>
</details>

<details>
<summary><b>Test Case Criteria</b></summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/31c732d5-6201-4eda-8ff0-4ba5eac327b9" alt="order_09-test-case" width="1000"/>
</details>

## Test Step

**Test Step Video:** [Youtube](https://youtu.be/rBZOoOHxBJc)

**Test Step Image:**

<details>
<summary><b>1. Visit:</b> Visit 'Products' page. Click the sidebar brands ‘Polo’ to go to the Brands page. </summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/42b7c35b-d6e0-4f5d-9ca4-0c46e29a9467" alt="order_09-01-01" width="1000"/>
</details>


<details>
<summary><b>2. View:</b> View the product’s detail of ‘Blue Top’ by clicking the product card's button 'View Product' in ‘Feature items’ section.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/c02bdd50-5c24-422d-8286-4b260d87f94b" alt="order_09-02-01" width="1000"/>
</details>


<details>
<summary><b>3. Add:</b> Check product details. Select product qty and add a product to 'Cart' by clicking the button 'Add to cart' and click ‘Continue Shopping’ from the modal popup after adding the product.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/42883fb9-d448-4667-bd69-54ffc305bd5e" alt="order_09-03-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/81b3a51e-30e7-4a2d-8a81-50f9a3a009b2" alt="order_09-03-02" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/6375ce7b-02f3-4ea3-885e-163051cbd3dc" alt="order_09-03-03" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/f3485f79-f07d-4cd8-a89c-3a81f5c25d7e" alt="order_09-03-04" width="1000"/>
</details>


<details>
<summary><b>4. Shopping Cart Page:</b> Visit ‘Cart’ page after adding the product to checkout the order. Check 'Cart Info' table that adds the 1st product correctly and click the button 'Proceed to checkout' to checkout the order.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/d4c11aed-0d22-465b-8065-2392de46127e" alt="order_09-04-00" width="1000"/>
<br><b>Product 01</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/436a1ca7-561e-4544-974d-5615d2af7700" alt="order_09-04-01-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/d585731d-4c74-494c-a670-33599917b058" alt="order_09-04-01-02" width="1000"/>
</details>


<details>
<summary><b>5. Login/Signup Page:</b> Visit 'Signup/Login' page to login with ‘automatedUser’ and check login success. </summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/eb586e5b-a1f9-44dd-8474-1f9bf70bf116" alt="order_09-05-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/29ccd4e3-e590-42aa-829e-a919c1c2c223" alt="order_09-05-02" width="1000"/>
</details>


<details>
<summary><b>6. Visit:</b> Visit 'Home' page. Click the sidebar category ‘Women > Dress’ to go to Category page. </summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/b3171acd-eaf4-4e0d-b041-5f6cda1170ff" alt="order_09-06-01" width="1000"/>
</details>


<details>
<summary><b>7. Add:</b> Add a product ‘Stylish Dress’ to 'Cart' by clicking the product card's button 'Add To Cart' in ‘Feature items’ section and click ‘View Cart’ from the modal popup after adding the product to checkout the order.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/e1d701d0-5c70-4c8c-8f3f-96f22b96c9f9" alt="order_09-07-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/d2a1257d-4ef6-4fb6-ba42-c6ea78c0c7f3" alt="order_09-07-02" width="1000"/>
</details>


<details>
<summary><b>8. Shopping Cart Page:</b> Check 'Cart Info' table that adds the 2nd product correctly. But the test script returns ‘Failed’ as the order of the product is not correct the 2nd product is 1st row, not 2nd row.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/4c759481-d1e4-4e45-a2ea-fd087750fecf" alt="order_09-08" width="1000"/>
</details>



