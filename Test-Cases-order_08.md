## About Test Case
**Test Case:** order_08

**Test Case Type:** Test Function (Positive) 

**Test Case Detail:**  
* **Order: Product 01 (Add)** 
  -  Page: Home page
  -  Section: Feature items
  -  Action: Add from 'product card'
  -  Product: ‘Blue Top’ 1 qty
  -  Login/Signup: Signup before adding product.

* **Order: Product 02 (Add)** 
  -  Page: Products page
  -  Section: Sidebar ‘Category’ click ‘Women > Dress’
  -  Action: Add from 'View Product' page
  -  Product: ‘Stylish Dress’ 2 qty
  -  Login/Signup: -
  
* **Order: Product 01 (Delete)** 
  -  Page: Cart page
  -  Section: Cart info table
  -  Action: Delete ‘Blue Top’ at 1st row
  -  Login/Signup: -
  
* **Order: Product 03 (Add)** 
  -  Page: Home page
  -  Section: Sidebar ‘Brands' click ‘Polo’
  -  Action: Add from 'View Product' page
  -  Product: ‘Fancy Green Top’ 3 qty
  -  Login/Signup: -

* **Order: Product 02 (Add-on)** 
  -  Page: Home page
  -  Section: Sidebar ‘Brands' click ‘Madame’
  -  Action: Add from 'View Product' page
  -  Product: ‘Stylish Dress’ 2 qty
  -  Login/Signup: -
  
  
* **User Account:** noCompanyUser
* **Paymen Account:** noCompanyCard
* **Payment Result:** Success

**Expected Result:** Buy ‘Stylish Dress’ of the correct 4 qty and ‘Fancy Green Top’ of the correct 3 qty successfully with the invoice is correct with username and order summary.


<details>
<summary><b>Test Case Criteria</b></summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/c79ee7d8-c9dc-40d0-b906-8da918ad44d8" alt="order_08-test-case" width="1000"/>
</details>

## Test Step

**Test Step Video:** [Youtube](https://youtu.be/vKrZ1Q1668s)

**Test Step Image:**

<details>
<summary><b>1. Login/Signup Page:</b> Visit 'Signup/Login' page to signup with ‘noCompanyUser’ and check signup and login success.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/9335dfd1-3dd9-4410-99fa-6966becb85da" alt="order_08-01-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/7446f2a1-8f4f-4b4a-9abc-88860639643b" alt="order_08-01-02" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/3066e5f4-e64a-4ac4-8a6d-535b7142b017" alt="order_08-01-03" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/b0a44e5d-ec5f-4ccc-ba2f-677c04719d4e" alt="order_08-01-04" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/0f6b9330-aa32-4111-8301-fa5163f7118d" alt="order_08-01-05" width="1000"/>
</details>


<details>
<summary><b>2. Add:</b> Visit 'Home' page. Add a product ‘Blue Top’ to 'Cart' by clicking the product card's button 'Add To Cart' in ‘Feature items’ section and click ‘Continue Shopping’ from the modal popup after adding the product.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/29d815bd-47a3-4e06-9020-6951319b6c9e" alt="order_08-02-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/5c166009-1c52-4b59-8f53-8d482799c0a6" alt="order_08-02-02" width="1000"/>
</details>


<details>
<summary><b>3. Shopping Cart Page:</b> Visit ‘Cart’ page after adding the product to checkout the order. Check 'Cart Info' table that adds the 1st product correctly.</summary>
<br><b>Product 01</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/72c526b6-33da-405f-9a16-980f2338adb6" alt="order_08-03-01-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/02eaa2f5-6474-4bba-ac5e-8c62c6ccbc6b" alt="order_08-03-01-02" width="1000"/>
</details>


<details>
<summary><b>4. Visit:</b> Visit 'Products' page. Click the sidebar category ‘Women > Dress’ to go to Category page.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/2cbcf0cb-aa75-4f72-920a-7312861c7f9a" alt="order_08-04-01" width="1000"/>
</details>


<details>
<summary><b>5. View:</b> View the product’s detail of ‘Stylish Dress’  by clicking the product card's button 'View Product' in ‘Feature items’ section. </summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/251467fb-b5be-4e71-8a0a-04f667992f05" alt="order_08-05-01" width="1000"/>
</details>


<details>
<summary><b>6. Add:</b> Select product qty as 2 and add a product to 'Cart' by clicking the button 'Add to cart' and click ‘Continue Shopping’ from the modal popup after adding the product.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/eccd76f7-174b-41d8-a755-8c463466e2a1" alt="order_08-06-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/66518186-303d-4b00-a16f-be3cac7b0112" alt="order_08-06-02" width="1000"/>
</details>


<details>
<summary><b>7. Shopping Cart Page:</b> Visit ‘Cart’ page after adding the product to checkout the order. Check 'Cart Info' table that adds the 2nd product correctly.</b><br></summary>
<br><b>Product 01</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/c25107a1-22ff-46f3-97c5-588eb360be24" alt="order_08-07-01-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/dcc41471-5457-4675-a1a0-37866360cbab" alt="order_08-07-01-02" width="1000"/>
<br><b>Product 02</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/950ac9a8-6dcf-4cbf-8c34-f2edb6a88618" alt="order_08-07-02-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/7a95fce2-fb82-4b0f-9505-cc75503ee365" alt="order_08-07-02-02" width="1000"/>
</details>


<details>
<summary><b>8. Delete:</b> Visit ‘Cart’ page. Delete the product ‘Blue Top’  from 'Cart Info' table by clicking ‘x’ icon in 1st row.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/bd794f81-6943-4d2b-b326-1384e10abe93" alt="order_08-08-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/3155756b-2941-4d29-8fae-220b843f5de2" alt="order_08-08-02" width="1000"/>
</details>


<details>
<summary><b>9. Shopping Cart Page:</b> Check 'Cart Info' table that only has the 2nd product after delete the 1st product.</b><br></summary>
<br><b>Product 02</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/e4f6ba2e-84d2-437a-926b-8094351b15da" alt="order_08-09-02-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/4cd94efe-9106-4e25-98a1-eaf2b3b0fc1f" alt="order_08-09-02-02" width="1000"/>
</details>


<details>
<summary><b>10. Visit:</b> Visit 'Home' page. Click the sidebar brands ‘Polo’ to go to the Brands page. </summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/9cad7f09-0492-4800-a0d3-22accee3bb5b" alt="order_08-10-01" width="1000"/>
</details>


<details>
<summary><b>11. View:</b> View the product’s detail of ‘Fancy Green Top’ by clicking the product card's button 'View Product' in ‘Feature items’ section.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/7958f531-97ac-45a2-8397-4464b92b713f" alt="order_08-11-01" width="1000"/>
</details>


<details>
<summary><b>12. Add:</b> Select product qty as 3 and add a product to 'Cart' by clicking the button 'Add to cart' and click ‘Continue Shopping’ from the modal popup after adding the product.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/cdcff5e4-d366-4cbf-bfd1-044b14fa563d" alt="order_08-12-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/4855375d-d4e4-4f6d-8002-5d7c1c1cfea0" alt="order_08-12-02" width="1000"/>
</details>


<details>
<summary><b>13. Shopping Cart Page:</b> Check 'Cart Info' table that adds the 3th product correctly.</b><br></summary>
<br><b>Product 02</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/d14b9999-238b-46fa-b610-5c03ef361717" alt="order_08-13-02-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/be7e619a-cafe-4e3e-8b8c-d62f9937fcf8" alt="order_08-13-02-02" width="1000"/>
<br><b>Product 03</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/40951557-8ab3-4223-bdcd-14e1159aa930" alt="order_08-13-03-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/2b39e9b2-fe74-406c-ae76-023e1549315d" alt="order_08-13-03-02" width="1000"/>
</details>


<details>
<summary><b>14. Visit:</b> Visit 'Products' page. Click the sidebar brands ‘Madame’ to go to the Brands page. </summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/07ad38d8-dc47-46d4-bd54-520a04d7432d" alt="order_08-14-01" width="1000"/>
</details>


<details>
<summary><b>15. View:</b> View the product’s detail of ‘Stylish Dress’ by clicking the product card's button 'View Product' in ‘Feature items’ section.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/2504cd4a-a958-47dc-9b90-613f818d58cf" alt="order_05-15-01" width="1000"/>
</details>


<details>
<summary><b>16. Add-on:</b> Select product qty as 2 and add a product to 'Cart' by clicking the button 'Add to cart' and click ‘Continue Shopping’ from the modal popup after adding the product.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/30f1d75b-37fd-49b6-a4bc-c3cd67c2a9d7" alt="order_08-16-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/9ac23e0d-e288-42b9-843f-19fa300cb0a4" alt="order_08-16-02" width="1000"/>
</details>


<details>
<summary><b>17. Shopping Cart Page:</b> Visit ‘Cart’ page after adding the product to checkout the order. Check 'Cart Info' table that add-ons the product correctly and click the button 'Proceed to checkout' to checkout the order.</b><br></summary>
<br><b>Product 02</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/543c4ef0-3c7b-4e91-aadb-69977fb247c7" alt="order_08-17-02-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/5f26aff9-b47c-4f6d-9ea4-4786b869f835" alt="order_08-17-02-02" width="1000"/>
<br><b>Product 03</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/012e2f41-777c-4cea-ab7a-d9d0415e3b77" alt="order_08-17-03-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/8a1c11e5-5e10-47b3-8388-d69cd5aa3ec8" alt="order_08-17-03-02" width="1000"/>
</details>


<details>
<summary><b>18. Checkout Page:</b> Check the delivery address's detail and billing address's detail is ‘noCompanyUser’ information. Check the order's detail and the order's total are correct. Write a comment then click the button 'Pay and Confirm Order' to checkout the order.</summary>
<br><b>Your Delivery Address</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/28d7fe95-d3c3-45a3-82f9-8f6ca55587a4" alt="order_06-18-01-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/80875a20-af07-4959-86d2-f8669164e951" alt="order_06-18-01-02" width="1000"/>

<br><b>Your Billing Address</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/136adef8-8a46-4495-b3af-0c7142915bf8" alt="order_06-18-02-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/ddd5d6ef-3030-4434-b264-697248f4cd8f" alt="order_06-18-02-02" width="1000"/>

<br><b>Review Your Order: Product 02</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/248d7259-bbdc-4e42-91aa-43ea53d0556a" alt="order_06-18-03-02-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/c1e59ff4-3242-4ea3-b62f-5242eaafc728" alt="order_06-18-03-02-02" width="1000"/>

<br><b>Review Your Order: Product 03</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/c393085a-8a0b-4267-b649-efed9e0bc799" alt="order_06-18-03-03-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/2658184b-c3ac-4ec7-af38-7ae73a917ecb" alt="order_06-18-03-03-02" width="1000"/>

<br><b>Review Your Order: Total</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/25c397ac-a240-4f1a-b849-4303d9dc90f9" alt="order_06-18-03-total" width="1000"/>

<br><b>Comment</b><br>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/42e4b81e-6c6d-4c9d-9570-aefe855ea9b6" alt="order_06-18-04" width="1000"/>
</details>

<details>
<summary><b>19. Payment Page:</b> Filled payment detail of ‘noCompanyCard’ then click 'Place Order' button to checkout the order.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/10d0ff34-e0d6-401c-851b-685b2527131c" alt="order_06-19" width="1000"/>
</details>

<details>
<summary><b>20. Order Placed Page:</b> Click the button ‘Download Invoice’ to download the file invoice and check text in the file invoice is correct with username and order summary.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/32188bf5-22a3-4aaf-92b7-0ea0cdd6e2b3" alt="order_06-20" width="1000"/>
</details>


<details>
<summary><b>21. Delete Account:</b> Delete ‘noCompanyUser’ account by clicking ‘Delete Account’ in the menu header. Check delete account success.</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/395c109c-3841-4db8-b1ba-404f8970bd33" alt="order_06-21-01" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/cbe32aa1-8de7-4207-9fdd-7d009c6845ab" alt="order_06-21-02" width="1000"/>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/cab6913b-6293-4087-b2c2-559138e353e5" alt="order_06-21-03" width="1000"/>
</details>

