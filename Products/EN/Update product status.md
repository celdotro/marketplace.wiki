# About
* Update product's status

# Class
celmarket\Products\ProductsUpdate

# Method
updateStatus

# API
* method: products
* action: updateStatus
 
# Parameters
* model = product's model
* status = product's status

# Response
An object with the following attributes
* status = 1 -> operation was successfully executed

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Products/16.updateStatus.php](https://github.com/celdotro/marketplace_examples/blob/master/Products/16.updateStatus.php)

# Example - JSON
```JSON
{
  "request": {
   "model": "X",
   "status": 1 
  },
  
  "response": {
    "status": 1
  }
}
```