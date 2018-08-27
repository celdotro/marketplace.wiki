# About
* Adds a new pick-up address that will be sent to couriers

# Class
celmarket\Admin\AdminAddress

# Method
addAddress

# Parameters
* address = new pick-up address
* id_curier = courier's ID (optional)

# Response
An object with the following attributes
* address = address
* courier = used courier
* accData = courier's account data

# Example
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/4.addAddress.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/4.addAddress.php)