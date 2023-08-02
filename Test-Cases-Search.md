## About

**All Test Cases Test Steps Video:** [Video (Youtube)](https://youtu.be/nPZcFrLfo2E)

| Name  | Test Case Type | Test Step  |  Detail  |  Expected Result  | 
| ------------- |:-------------:|:-------------:|:-------------:|:-------------:|
| search_01      | Test Function (Positive)    | [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Search#test-case-search_01) <br> [Test Step: Video (Youtube)](https://youtu.be/nPZcFrLfo2E) | Visit 'Products' page. Search the product in the search box by the text 'Blue'. | Check product cards on Search page shows all products of product category or name including 'Blue'. |
| search_02      | Test Function (Positive)    | [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Search#test-case-search_02) <br> [Test Step: Video (Youtube)](https://youtu.be/nPZcFrLfo2E?t=29) | Visit 'Products' page. Search the product in the search box by the text 'tshirt'. | Check product cards on Search page shows all products of product category or name including 'tshirt'. |
| search_03      | Test Function (Positive)    | [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Search#test-case-search_03) <br> [Test Step: Video (Youtube)](https://youtu.be/nPZcFrLfo2E?t=58) | Visit 'Products' page. Search the product in the search box by the text 'top'. | Check product cards on Search page shows all products of product category or name including 'top'. |
| search_04      | Test Function (Positive)    | [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Search#test-case-search_04) <br> [Test Step: Video (Youtube)](https://youtu.be/nPZcFrLfo2E?t=96) |  Visit 'Products' page. Search the product in the search box by the text 'shirt'. | Check product cards on Search page shows all products of product category or name including 'shirt'. |
| search_05      | Test Function (Positive)    | [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Search#test-case-search_05) <br> [Test Step: Video (Youtube)](https://youtu.be/nPZcFrLfo2E?t=130) | Visit 'Products' page. Search the product in the search box by the text 'men'. | Check product cards on Search page shows all products of product category or name including 'men'. |
| search_06      | Test Function (Positive)    | [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Search#test-case-search_06) <br> [Test Step: Video (Youtube)](https://youtu.be/nPZcFrLfo2E?t=149) | Visit 'Products' page. Search the product in the search box by the text 'polo'. | Check product cards on Search page shows all products of product category or name including 'polo'. |
| search_07      | Test Function (Positive)    | [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Search#test-case-search_07) <br> [Test Step: Video (Youtube)](https://youtu.be/nPZcFrLfo2E?t=168) | Visit 'Products' page. Search the product in the search box by the text '-'. | Check product cards on Search page shows all products of product category or name including '-'. |
| search_08      | Test Function (Positive)    | [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Search#test-case-search_08) <br> [Test Step: Video (Youtube)](https://youtu.be/nPZcFrLfo2E?t=204) | Visit 'Products' page. Search the product in the search box by the text ''. | Check product cards on Search page shows all products. |
| search_09      | Test Function (Positive)    | [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Search#test-case-search_09) <br> [Test Step: Video (Youtube)](https://youtu.be/nPZcFrLfo2E?t=301) | Visit 'Products' page. Search the product in the search box by the text ' tshirt'. | Check product cards on Search page shows all products of product category or name including ' tshirt'. |
| search_10      | Test Function (Negative)    | [Test Step: Wiki](https://github.com/awika-varathon/automationexercise/wiki/Test-Cases-Search#test-case-search_10) <br> [Test Step: Video (Youtube)](https://youtu.be/nPZcFrLfo2E?t=317) | Visit 'Products' page. Search the product in the search box by the text 'pola'. | Check product cards on Search page shows all products of product category or name including 'pola'. |

## How To Run Test

#### 1. Open spec file `e2eTest_search.cy.js` in folder `cypress/e2e/scripts/test_checkProducts` Set test case in e2eTestCaseArray based on test case type 'search' to loop test all test cases that set in array and save changes.
<img src="" alt="how-to-run-1" width="800"/>

#### 2. Run command 
<details>
<summary><b>Open Cypress: </b>by 'npx cypress open'. E2E Tesing >> Choose a browser as 'Chrome' >> Select '2e2/scripts/test_checkProducts' spec 'e2eTest_search.cy.js' to run spec >> Waiting for test results.</summary>
<img src="" alt="how-to-run-2-1" width="800"/>
</details>

<details>
<summary><b>Run test from command: </b>by 'npm run search' which set as scripts in file 'package.json' to run test from spec file `e2eTest_search.cy.js` >> Waiting for test results with video recording.</summary>
<img src="" alt="how-to-run-2-2" width="800"/>
</details>

## How To Set Test Case Criteria

After running the spec, the script from file `test_checkProducts.js` in folder `cypress/support/test_scripts` will get the website page config from file `websiteMenuConfig.json` in folder `cypress/fixtures/configJSON` as the object to visit page which is 'Products' page and search product with `searchText` in the search box then check products after the search has to equal products from file `productsConfig.json` in folder `cypress/fixtures/configJSON` that product category or name has to contain `searchText`.




<details>
<summary><b>Scripts: </b>Get website page config as object to visit 'Products' page. Search products with `searchText` in the search box then check products.</summary>
<img src="" alt="criterial-1" width="800"/>
<img src="" alt="criterial-2" width="800"/>
</details>

<details>
<summary><b>Config: </b>The website page config from file 'websiteMenuConfig.json'</summary>
<img src="https://github.com/awika-varathon/automationexercise/assets/109526119/8bd312ff-47ee-4d00-81f3-29d5cf642338" alt="config-1" width="800"/>
</details>

<details>
<summary><b>Config: </b>The website product details from file 'productsConfig.json'</summary>
<img src="" alt="config-2" width="800"/>
</details>

***

### Test Cases Array: Criteria Keys & Sample Values 
* **type:** Test case type which is 'search'.
* **testCaseName:** Test case name starts with 'search_'. (e.g. 'search_01')
* **page:** Object key to get the website page config which is 'products'.  
* **searchText:** Text to search in the search box. (e.g. 'Blue')


**e.g.** e2eTestCaseArray = [{ type: 'search', testCaseName: 'search_01', page: 'products', searchText: 'Blue' }]


## Test Case: search_01

**Test Case:** search_01

**Test Case Type:** Test Function (Positive) 

**Test Case Detail:** Visit 'Products' page. Search the product in the search box by the text 'Blue'.

**Expected Result:** Check product cards on Search page shows all products of product category or name including 'Blue'.

**Note:** This case will show all products that product’s name includes 'Blue'.

**Test Case Criteria:** { type: 'search', testCaseName: 'search_01', page: 'products', searchText: 'Blue' }

**Test Step Video:** [Youtube](https://youtu.be/nPZcFrLfo2E)

**Test Step Image:**
<details>
<summary><b>1. Search:</b> Visit 'Products' page. Search the product in the search box by the text 'Blue'.</summary>
<img src="" alt="search_01-01" width="1000"/>
</details>

<details>
<summary><b>2. Check:</b> Check product cards on Search page that shows all products of product category or product name including 'Blue'. </summary>
<img src="" alt="search_01-02-01" width="1000"/>
<img src="" alt="search_01-02-02" width="1000"/>
</details>


## Test Case: search_02

**Test Case:** search_02

**Test Case Type:** Test Function (Positive) 

**Test Case Detail:** Visit 'Products' page. Search the product in the search box by the text 'tshirt'.

**Expected Result:** Check product cards on Search page shows all products of product category or name including 'tshirt'.

**Note:** This case will show all products that product’s category includes 'tshirt' which is only all products in the category 'Men > Tshirts'.

**Test Case Criteria:** { type: 'search', testCaseName: 'search_02', page: 'products', searchText: 'tshirt' }

**Test Step Video:** [Youtube](https://youtu.be/nPZcFrLfo2E?t=29)

**Test Step Image:**
<details>
<summary><b>1. Search:</b> Visit 'Products' page. Search the product in the search box by the text 'tshirt'.</summary>
<img src="" alt="search_02-01" width="1000"/>
</details>

<details>
<summary><b>2. Check:</b> Check product cards on Search page that shows all products of product category or product name including 'tshirt'. </summary>
<img src="" alt="search_02-02-01" width="1000"/>
<img src="" alt="search_02-02-02" width="1000"/>
</details>


## Test Case: search_03

**Test Case:** search_03

**Test Case Type:** Test Function (Positive) 

**Test Case Detail:** Visit 'Products' page. Search the product in the search box by the text 'top'.

**Expected Result:** Check product cards on Search page shows all products of product category or name including 'top'.

**Note:** This case will show all products that product’s category includes 'top' which is all products in the category 'Women > Tops' and 'Kids > Tops & Shirts'.

**Test Case Criteria:** { type: 'search', testCaseName: 'search_03', page: 'products', searchText: 'top' }

**Test Step Video:** [Youtube](https://youtu.be/nPZcFrLfo2E?t=58)

**Test Step Image:**
<details>
<summary><b>1. Search:</b> Visit 'Products' page. Search the product in the search box by the text 'top'.</summary>
<img src="" alt="search_03-01" width="1000"/>
</details>

<details>
<summary><b>2. Check:</b> Check product cards on Search page that shows all products of product category or product name including 'top'. </summary>
<img src="" alt="search_03-02-01" width="1000"/>
<img src="" alt="search_03-02-02" width="1000"/>
</details>


## Test Case: search_04

**Test Case:** search_04

**Test Case Type:** Test Function (Positive) 

**Test Case Detail:** Visit 'Products' page. Search the product in the search box by the text 'shirt'.

**Expected Result:** Check product cards on Search page shows all products of product category or name including 'shirt'.

**Note:** This case will show all products that product’s category includes 'shirt' which is all products in the category 'Men > Tshirts' and 'Kids > Tops & Shirts'.

**Test Case Criteria:** { type: 'search', testCaseName: 'search_04', page: 'products', searchText: 'shirt' }

**Test Step Video:** [Youtube](https://youtu.be/nPZcFrLfo2E?t=96)

**Test Step Image:**
<details>
<summary><b>1. Search:</b> Visit 'Products' page. Search the product in the search box by the text 'shirt'.</summary>
<img src="" alt="search_04-01" width="1000"/>
</details>

<details>
<summary><b>2. Check:</b> Check product cards on Search page that shows all products of product category or product name including 'shirt'. </summary>
<img src="" alt="search_04-02-01" width="1000"/>
<img src="" alt="search_04-02-02" width="1000"/>
</details>


## Test Case: search_05

**Test Case:** search_05

**Test Case Type:** Test Function (Positive) 

**Test Case Detail:** Visit 'Products' page. Search the product in the search box by the text 'men'.

**Expected Result:** Check product cards on Search page shows all products of product category or name including 'men'.

**Note:** This case will show all products that product’s name includes 'men'. Not all products in which a product user type is 'Men'.

**Test Case Criteria:** { type: 'search', testCaseName: 'search_05', page: 'products', searchText: 'men' }

**Test Step Video:** [Youtube](https://youtu.be/nPZcFrLfo2E?t=130)

**Test Step Image:**
<details>
<summary><b>1. Search:</b> Visit 'Products' page. Search the product in the search box by the text 'men'.</summary>
<img src="" alt="search_05-01" width="1000"/>
</details>

<details>
<summary><b>2. Check:</b> Check product cards on Search page that shows all products of product category or product name including 'men'. </summary>
<img src="" alt="search_05-02-01" width="1000"/>
<img src="" alt="search_05-02-02" width="1000"/>
</details>


## Test Case: search_06

**Test Case:** search_06

**Test Case Type:** Test Function (Positive) 

**Test Case Detail:** Visit 'Products' page. Search the product in the search box by the text 'polo'.

**Expected Result:** Check product cards on Search page shows all products of product category or name including 'polo'.

**Note:** This case will show all products that product’s name includes 'polo'. Not all products in which a product brand is 'Polo'.

**Test Case Criteria:** { type: 'search', testCaseName: 'search_06', page: 'products', searchText: 'polo' }

**Test Step Video:** [Youtube](https://youtu.be/nPZcFrLfo2E?t=149)

**Test Step Image:**
<details>
<summary><b>1. Search:</b> Visit 'Products' page. Search the product in the search box by the text 'polo'.</summary>
<img src="" alt="search_06-01" width="1000"/>
</details>

<details>
<summary><b>2. Check:</b> Check product cards on Search page that shows all products of product category or product name including 'polo'. </summary>
<img src="" alt="search_06-02-01" width="1000"/>
<img src="" alt="search_06-02-02" width="1000"/>
</details>



## Test Case: search_07

**Test Case:** search_07

**Test Case Type:** Test Function (Positive) 

**Test Case Detail:** Visit 'Products' page. Search the product in the search box by the text '-'.

**Expected Result:** Check product cards on Search page shows all products of product category or name including '-'.

**Note:** This case will show all products that product’s name includes '-'.

**Test Case Criteria:** { type: 'search', testCaseName: 'search_07', page: 'products', searchText: '-' }

**Test Step Video:** [Youtube](https://youtu.be/nPZcFrLfo2E?t=168)

**Test Step Image:**
<details>
<summary><b>1. Search:</b> Visit 'Products' page. Search the product in the search box by the text '-'.</summary>
<img src="" alt="search_07-01" width="1000"/>
</details>

<details>
<summary><b>2. Check:</b> Check product cards on Search page that shows all products of product category or product name including '-'. </summary>
<img src="" alt="search_07-02-01" width="1000"/>
<img src="" alt="search_07-02-02" width="1000"/>
</details>



## Test Case: search_08

**Test Case:** search_08

**Test Case Type:** Test Function (Positive) 

**Test Case Detail:** Visit 'Products' page. Search the product in the search box by the text ''.

**Expected Result:** Check product cards on Search page shows all products.

**Test Case Criteria:** { type: 'search', testCaseName: 'search_08', page: 'products', searchText: '-' }

**Test Step Video:** [Youtube](https://youtu.be/nPZcFrLfo2E?t=204)

**Test Step Image:**
<details>
<summary><b>1. Search:</b> Visit 'Products' page. Search the product in the search box by the text ''.</summary>
<img src="" alt="search_08-01" width="1000"/>
</details>

<details>
<summary><b>2. Check:</b> Check product cards on Search page that shows all products. </summary>
<img src="" alt="search_08-02-01" width="1000"/>
<img src="" alt="search_08-02-02" width="1000"/>
</details>



## Test Case: search_09

**Test Case:** search_09

**Test Case Type:** Test Function (Positive) 

**Test Case Detail:** Visit 'Products' page. Search the product in the search box by the text ' tshirt'.

**Expected Result:** Check product cards on Search page shows all products of product category or name including ' tshirt'.

**Note:** This case will show all products that product’s name includes ' tshirt' which is not all products in the category 'Men > Tshirts'.

**Test Case Criteria:** { type: 'search', testCaseName: 'search_09', page: 'products', searchText: ' tshirt' }

**Test Step Video:** [Youtube](https://youtu.be/nPZcFrLfo2E?t=301)

**Test Step Image:**
<details>
<summary><b>1. Search:</b> Visit 'Products' page. Search the product in the search box by the text ' tshirt'.</summary>
<img src="" alt="search_09-01" width="1000"/>
</details>

<details>
<summary><b>2. Check:</b> Check product cards on Search page that shows all products of product category or product name including ' tshirt'. </summary>
<img src="" alt="search_09-02-01" width="1000"/>
<img src="" alt="search_09-02-02" width="1000"/>
</details>



## Test Case: search_10

**Test Case:** search_10

**Test Case Type:** Test Function (Negative) 

**Test Case Detail:** Visit 'Products' page. Search the product in the search box by the text 'pola'.

**Expected Result:** Check product cards on Search page shows all products of product category or name including 'pola'.

**Note:** This case will show no product.

**Test Case Criteria:** { type: 'search', testCaseName: 'search_10', page: 'products', searchText: 'pola' }

**Test Step Video:** [Youtube](https://youtu.be/nPZcFrLfo2E?t=317)

**Test Step Image:**
<details>
<summary><b>1. Search:</b> Visit 'Products' page. Search the product in the search box by the text 'pola'.</summary>
<img src="" alt="search_10-01" width="1000"/>
</details>

<details>
<summary><b>2. Check:</b> Check product cards on Search page that shows all products of product category or product name including 'pola'. </summary>
<img src="" alt="search_10-02" width="1000"/>
</details>