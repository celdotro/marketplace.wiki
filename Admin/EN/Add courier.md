# About
* Sends an email with a request to add a new courier

# Class
celmarket\Admin\AdminAddress

# Method
addCourier

# API
* method: admininfo
* action: addCourier
 
# Parameters
* name = courier's name

# Response
An object with the following attributes
* success = 1 - operation was successfully executed

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/18.addCourier.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/18.addCourier.php)

# Example - JSON
```JSON
{
  "request": {
    "name": "X"
  },
  
  "response": {
    "success": 1
  }
}
```