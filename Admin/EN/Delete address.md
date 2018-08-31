# About
* Delete a pick-up point's address
* If there are undelivered orders on the address, then it won't be deleted

# Class
celmarket\Admin\AdminAddress

# Method
deleteAddress

# API
* method: admininfo
* action: deleteAddress
 
# Parameters
* id = ID of the address to be deleted

# Response
An object with the following attributes
* deleted = address was successfully deleted

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/7.deleteAddress.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/7.deleteAddress.php)

# Example - JSON
```JSON
{
  "request": {
   "id": 1 
  },
  
  "response": {
    "deleted": 1
  }
}
```