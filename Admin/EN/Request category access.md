# About
* Request access to category

# Class
celmarket\Admin\AdminInformation

# Method
requestCategoryAccess

# Parameters
* categ_id = category's ID

# API
* method: admininfo
* action: requestCategoryAccess
 
# Response
An object with the following attributes
* success = 1 -> operation was successfully executed

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/32.requestCategoryAccess.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/32.requestCategoryAccess.php)

# Example - JSON
```JSON
{
  "request": {
   "categ_id": 1 
  },
  
  "response": {
    "success": 1
  }
}
```