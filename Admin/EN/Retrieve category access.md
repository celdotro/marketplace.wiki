# About
* Retrieve information about category access

# Class
celmarket\Admin\AdminInformation

# Method
getCategoriesAccess

# Parameters
* (none)

# Response
An object with the following attributes
* (object's attribute) = category
  * if it is a leaf
    * id = category's ID
    * access = whether it has access or not
    * name = category's name
  * if it isn't
    * access = whether it has access or not
    * name = category's name
    * subcategories
    
# Example
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/31.getCategoriesAccess.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/31.getCategoriesAccess.php)