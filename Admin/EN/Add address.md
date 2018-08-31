# About
* Adds a new pick-up address that will be sent to couriers

# Class
celmarket\Admin\AdminAddress

# Method
addAddress

# API
* method: admininfo
* action: editAddress
 
# Parameters
* address = new pick-up address
* id_curier = courier's ID (optional)
* accData = courier's account data

# Response
An object with the following attributes
* address = address
* courier = used courier

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/4.addAddress.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/4.addAddress.php)

# Example - JSON
```JSON
{
  "request": {
    "address": "x",
    "id_curier": 0,
    "accData": [
      "prop1": "val1",
      "prop2": "val2"
    ]
  },
  
  "response": {
    "address": "x",
    "courier": 0
  }
}
```