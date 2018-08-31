# About
Reactivates a cancelled order

# Class
celmarket\Orders\OrdersStatus

# Method
reactivateOrder

# API
* method: orders
* action: reactivateOrder 
 
# Parameters
* cmd = order's ID

# Response
An object with the following attributes
* success = 1 - the operation was successful

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Orders/12.reactivateOrder.php](https://github.com/celdotro/marketplace_examples/blob/master/Orders/12.reactivateOrder.php)

# Example - JSON
```JSON
{
  "request": {
   "cmd": 1 
  },
  
  "response": {
    "success": 1
  }
}
```