# About
* Retrieve information about category access

# Class
celmarket\Admin\AdminInformation

# Method
getCategoriesAccess

# API
* method: admininfo
* action: getCategoriesAccess
 
# Parameters
* (none)

# Response
An object with the following attributes
* categories = category list
  * id = category's ID
  * access = whether it has access or not
  * name = category's name
  * children = category's children
* access = categories to which the current affiliate already has access
    
# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/31.getCategoriesAccess.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/31.getCategoriesAccess.php)

# Example - JSON
```JSON
{
  "request": {
    
  },
  
  "response": {
   "categories": [
    {
      "id": 1,
      "access": 0,
      "name": "X",
      "children": []
    }
   ],
   "access": "X"
  }
}
```