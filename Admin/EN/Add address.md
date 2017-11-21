# About
* Adds a new pick-up address that will be sent to couriers
* The address will be checked against Google Maps and the response will be stored in the database. In order to store relevant data, provide as many details as possible.

# Class
celmarket\Admin\AdminAddress

# Method
addAddress

# Parameters
* address = new pick-up address
* id_curier = courier's ID (optional)
  * 0 = FAN Courier
  * 1 = NemoExpress

# Response
An object with the following attributes
* address = address provided by Google Maps API
* courier = used courier

# Example
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/4.addAddress.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/4.addAddress.php)