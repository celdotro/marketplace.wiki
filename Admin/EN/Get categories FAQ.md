# About
* Retrieves categories with FAQ

# Class
celmarket\Admin\AdminInformation

# Method
getCategoriesFaq

# API
* method: admininfo
* action: getCategoriesFaq
 
# Parameters
(none)

# Response
An object with the following attributes
* categories = available categories -> array
  * (array element) = category
    * id = category's ID
    * name = category's name
    * cate

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/24.getCategoriesFaq.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/24.getCategoriesFaq.php)

# Example - JSON
```JSON
{
  "request": {
    
  },
  
  "response": {
   "id": 1,
   "name": "X",
   "cate": "X" 
  }
}
```