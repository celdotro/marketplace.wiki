# About
* Remove an MCC code linked to the current account

# Class
celmarket\Admin\AdminInformation

# Method
removeMccCode

# API
* method: admininfo
* action: removeMccCode
 
# Parameters
* mcc = MCC

# Response
An object with the following attributes
* success = 1 -> operation was successfully executed

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/29.removeMccCode.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/29.removeMccCode.php)

# Example - JSON
```JSON
{
  "request": {
   "mcc": "X" 
  },
  
  "response": {
    "success": 1
  }
}
```