# About
* Add an MCC code to current account

# Class
celmarket\Admin\AdminInformation

# Method
addMccCode

# API
* method: admininfo
* action: addMccCode
 
# Parameters
* mcc = MCC

# Response
An object with the following attributes
* success = 1 -> operation was successfully executed

# Example - PHP
> [https://githb.com/celdotro/marketplace_examples/blob/master/Admin/27.addMccCode.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/27.addMccCode.php)

# Example - JSON
```JSON
{
  "request": {
   "mcc": "X",
  },
  
  "response": {
    "message": "MCC-ul exista"
  }
}
```