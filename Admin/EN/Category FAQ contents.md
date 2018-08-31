# About
* Retrieve a category's FAQ contents

# Class
celmarket\Admin\AdminInformation

# Method
getCategoryFaqContent

# API
* method: admininfo
* action: getCategoryFaqContent
 
# Parameters
* category = category's ID

# Response
An object with the following attributes
* id = FAQ's ID
* cat_id = category's ID
* title = FAQ's title
* content = FAQ's contents
* cand = add date

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/25.getCategoriesFaqContent.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/25.getCategoriesFaqContent.php)

# Example - JSON
```JSON
{
  "request": {
   "category": 1 
  },
  
  "response": {
    "id": 1,
    "cat_id": 1,
    "title": "X",
    "content": "X",
    "cand": "2018-01-01 00:00:00"
  }
}
```