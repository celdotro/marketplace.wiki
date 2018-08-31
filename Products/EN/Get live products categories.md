# About
* Get live products for each category

# Class
celmarket\Products\ProductsList

# Method
getLiveProductsCategory

# API
* method: products
* action: getLiveProductsCategory
 
# Parameters
* (none)

# Response
An object with the following attributes
* categories = categories tree => array
   * (array element) = first level category
      * key = name
      * value = sub-categories => object
         * name = category's ID
         * value = category's name
* exception = exception categories => array
   * (array element) = category

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Products/14.getLiveProductsCategory.php](https://github.com/celdotro/marketplace_examples/blob/master/Products/14.getLiveProductsCategory.php)

# Example - JSON
```JSON
{
  "request": {
    
  },
  
  "response": {
    "categories": [
      "X"
    ],
    "exception": [
      "X"
    ]
  }
}
```