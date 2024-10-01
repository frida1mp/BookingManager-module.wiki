## TC1 Bookings

### TC1.1 Add new booking with invalid product ID

* Use case: UC1 Should throw error when attempting to make booking with invalid product ID
* Scenario: The correct error is thrown when the wrong product ID is added.
The main scenario of UC1 is tested where a new booking is attempted to be made with an invalid product ID.
Precondition:

### Test steps

* Make new booking with an invalid product ID using bookingManager.addBooking()
* Check that the error to be "Product not found."


### Expected
An error that shows the product is not available.


***

### TC1.2 Add new booking

* Use case: UC2 Validates a new booking is added.
* Scenario: The booking is added to the system.
The main scenario of UC2 is tested where a new booking is made and added to the system.
Precondition:

### Test steps

* Create a new product using bookingManager.addProduct()
* Create a new customer using bookingManager.addCustomer()
* Add new booking for the product and customer using bookingManager.addBooking()
* Check that the booking is added to system and has the correct name.


### Expected
Booking is added with the correct data.

***

### TC1.3 Gets all bookings

* Use case: UC3 Retrieves all bookings in the system.
* Scenario: Should show all bookings.
The main scenario of UC1 is tested where all bookings are retrieved.
Precondition:

### Test steps

* Create a new product using bookingManager.addProduct()
* Create a new customer using bookingManager.addCustomer()
* Add new booking for the product and customer using bookingManager.addBooking()
* Retrieve list of all bookings and check that the list contains at least one booking.


### Expected
At least one booking is retrieved.


***


### TC1.4 Cancel a booking.

* Use case: UC4 Booking is canceled.
* Scenario: Should remove the booking.
The main scenario of UC4 is tested where a booking is canceled and removed.
Precondition:

### Test steps

* Create a new product using bookingManager.addProduct()
* Create a new customer using bookingManager.addCustomer()
* Add new booking for the product and customer using bookingManager.addBooking()
* Cancel the same booking using bookingManger.cancelBooking()
* Check that booking is removed.

### Expected
Booking that is canceled is undefined.


| Test      | UC1 (Add booking with invalid prodId) | UC2 (Add new booking) | UC3 (Get all bookings) | UC3 (Cancel booking) |
| --------- | ---- | ---- |----| ----|                 
| TC1.1     | 1/OK              | 0                      | 0                      |
| TC1.2     | 0.                | 1/OK                   | 0                      |
| TC1.3     | 0                 | 0                      | 1/OK                   | 0                  |
| TC1.4     | 0                 | 0                      | 0                  | 1/OK                   |
| COVERAGE & SUCCESS| 1/OK    | 1/OK    | 1/OK | 1/OK |

### Comment

All tests passed.