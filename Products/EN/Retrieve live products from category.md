# About
* List all live products from a category
* Products belong to Corsar Online or other affiliates
* The maximum number of retrieved results is 50

# Class
celmarket\Products\ProductsList

# Method
getLiveProductsFromCategory

# API
* method: products
* action: getLiveProductsFromCategory
 
# Parameters
(Parameters written in bold are mandatory)
* **category** = category's ID
* start = start boundary
* limit = maximum number of returned products
* keyword = part of product's name

# Response
An object with the following attributes
* products_list = array of filtered products -> array
  * (array element) = product -> object
    * product_model = product's model
    * product_name = product's name
    * pret_f = price of the product's main supplier
    * manufacturers_name = manufacturer's name
* products_count = total number of filtered products (optional - listed only when the retrieved list starts from 0) 

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Products/12.getLiveProductsFromCategory.php](https://github.com/celdotro/marketplace_examples/blob/master/Products/12.getLiveProductsFromCategory.php)

# Example - JSON
```JSON
{
  "request": {
   "category": 1,
   "start": 0,
   "limit": 1,
   "keyword": "X" 
  },
  
  "response": {
    "product_list": [
      {
        "products_model": "X",
        "products_name": "X",
        "pret_f":  1,
        "manufacturers_name": "X"
      }
    ],
    "product_count": 1
  }
}
```