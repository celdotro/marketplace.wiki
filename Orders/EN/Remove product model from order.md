# About
* Remove a product model from an existing order

# Class
celmarket\Orders\OrdersUpdate

# Method
removeProductsFromOrder

# API
* method: orders
* action:  removeProductFromOrder
 
# Parameters
* order = order's ID
* arrProducts = array containg the model of products to be removed -> array
  * (element din array) = the model a of product to be removed

# Response
An object with the following attributes
* success = the operation was successful
  * 1 produs a fost sters = successfully removed one product
  * X produse au fost sterse = successfully removed X products

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Orders/8.removeProductsFromOrder.php](https://github.com/celdotro/marketplace_examples/blob/master/Orders/8.removeProductsFromOrder.php)

# Example - JSON
```JSON
{
  "request": {
   "order": 1,
   "arrProducts":[
    "X"
   ] 
  },
  
  "response": {
    "success": 1
  }
}
```