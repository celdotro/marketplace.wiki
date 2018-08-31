# About
Updates a transport tax

# Class
celmarket\Admin\AdminInformation

# Method
updateTransportTax

# API
* method: admininfo
* action: updateTransportTax
 
# Parameters
* id = category's ID
* newValue = new tax value
* impusa = tax is used without regard to the minimum sum

# Response
An object with the following attributes
* success = 1 - operation successfully executed

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/14.updateTransportTax.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/14.updateTransportTax.php)

# Example - JSON
```JSON
{
  "request": {
   "id": 1,
   "newValue": 1,
   "impusa": 1 
  },
  
  "response": {
    "success": 1
  }
}
```