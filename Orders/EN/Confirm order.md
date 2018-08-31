# About
* Confirms an existing order

# Class
celmarket\Orders\OrdersStatus

# Method
confirmOrder

# API
* method: orders
* action: confirmOrder
 
# Parameters
* order = order's id

# Response
An object with the following attributes
* success = 1 -> successfully confirmed

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Orders/9.confirmOrder.php](https://github.com/celdotro/marketplace_examples/blob/master/Orders/9.confirmOrder.php)

# Example - JSON
```JSON
{
  "request": {
   "order": 1 
  },
  
  "response": {
    "success": 1
  }
}
```