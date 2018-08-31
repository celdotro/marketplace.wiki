# About
* Gets a product's bonuses

# Class
celmarket\Products\ProductsBonus

# Method
getBonus

# API
* method: products
* action: getBonus
 
# Parameters
* model = product's model

# Response
An object with the following attributes
* (array) = bonuses
  * (array element) = bonus -> array
    * products_name = product's name
    * products_model = product's model
  
# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Products/5.getBonus.php](https://github.com/celdotro/marketplace_examples/blob/master/Products/5.getBonus.php)

# Example - JSON
```JSON
{
  "request": {
   "model": "X" 
  },
  
  "response": {
    "0": {
      "products_name": "X",
      "products_model": "X"
    }
  }
}
```