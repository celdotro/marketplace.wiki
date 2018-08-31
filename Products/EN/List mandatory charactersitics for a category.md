# About
* Lists the mandatory characteristics of a category

# Class
celmarket\Products\ProductsList

# Method
listCategoryMandatoryCharacteristics

# API
* method: products
* action: listCategoryMandatoryCharacteristics
 
# Parameters
* categ_id = category ID

# Response
An object with the following attributes
* (object's attribute) = characteristic's data
  * (name) = characteristic's ID
  * (value) = characteristic's name

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Products/11.getCategoryMandatoryCharacteristics.php](https://github.com/celdotro/marketplace_examples/blob/master/Products/11.getCategoryMandatoryCharacteristics.php)

# Example - JSON
```JSON
{
  "request": {
   "categ_id": 1 
  },
  
  "response": {
    "1": "X"
  }
}
```