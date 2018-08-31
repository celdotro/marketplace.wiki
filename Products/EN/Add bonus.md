# About
* Adds bonuses for the products that have been approved

# Class
celmarket\Products\ProductsBonus

# Method
addBonus

# API
* method: products
* action: addBonus 
 
# Parameters
* model = product's model
* bonus = bonus' models -> array
  * (array element) = the model of the bonus product

# Response
An object with the following attributes
* success = 1 -> successfully added
  
# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Products/4.addBonus.php](https://github.com/celdotro/marketplace_examples/blob/master/Products/4.addBonus.php)

# Example - JSON
```JSON
{
  "request": {
   "model": "X",
   "bonus":[
    "x"
   ] 
  },
  
  "response": {
    "success": 1
  }
}
```