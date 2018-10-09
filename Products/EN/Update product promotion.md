# About
* Update product's promotion

# Class
celmarket\Products\ProductsUpdate

# Method
updatePromotion

# API
* method: products
* action: updatePromotion
 
# Parameters
* model = product's model
* promotion = product's promotion
  * 0 = normal
  * 1 = promotion
  * 2 = stock clearing

# Response
An object with the following attributes
* success = 1 -> operation was successfully executed

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Products/21.updatePromotion.php](https://github.com/celdotro/marketplace_examples/blob/master/Products/21.updatePromotion.php)

# Example - JSON
```JSON
{
  "request": {
   "model": "X",
   "promotion": 0 
  },
  
  "response": {
    "success": 1
  }
}
```