# About
* Updates address information of a pick-up point
* The address will be checked against Google Maps and the response will be stored in the database. In order to store relevant data, provide as many details as possible.
* If there are undelivered orders on the address, then it won't be modified

# Class
celmarket\Admin\AdminAddress

# Method
editAddress

# API
* method: admininfo
* action: editAddress
 
# Parameters
* id = ID of the address to be edited
* address = new pick-up address
* courier = new courier's ID

# Response
An object with the following attributes
* address = address provided by Google Maps API

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/5.editAddress.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/5.editAddress.php)

# Example - JSON
```JSON
{
  "request": {
    "id": 1,
    "address": "x",
    "courier": 0
  },
  
  "response": {
    "address": "x"
  }
}
```