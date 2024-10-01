## TC1 Products

### TC1.1 Add new product

* Use case: UC1 Add product
* Scenario: Product gets added to products list with attributes.
The main scenario of UC1 is tested where a new product is attempeted to be added.
Precondition:

### Test steps

* Create a new product using bookingManager.addProduct()
* Verify that the product has been added and is defined.
* Check that the product has the correct name "Product A"


### Expected
The product is added with the correct data.


***

### TC1.2 Get all products

* Use case: UC2 Validates that all products stored are retrieved.
* Scenario: All products gets listed.
The main scenario of UC2 is tested where all products ar attempted to be displayed.
Precondition:

### Test steps

* Create a new product using bookingManager.addProduct()
* Retrieve all products using bookingManager.getAllProducts().
* Check that the product list contains at least one product.


### Expected
At least one product is retrieved.


***

### TC1.3 Remove a products

* Use case: UC3 Remove product.
* Scenario: Product is removed from storage.
The main scenario of UC1 is tested where a specific product is removed.
Precondition:

### Test steps

* Create a new product using bookingManager.addProduct()
* Remove the same product using by using its ID in bookingManager.removeProduct()
* Retrieve list of all products and check that the product is not apart of the list.


### Expected
The product is removed from list.


| Test      | UC1 (Add product) | UC2 (Get all products) | UC3 (Remove a product) | 
| --------- | ---- | ---- |----|                  
| TC1.1     | 1/OK              | 0                      | 0                      |
| TC1.2     | 0.                | 1/OK                   | 0                      |
| TC1.3     | 0                 | 0                      | 1/OK                   |
| COVERAGE & SUCCESS| 1/OK    | 1/OK    | 1/OK |

### Comment

All tests passed.