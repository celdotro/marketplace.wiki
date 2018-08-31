# About
* Cancels an order
* A valid reason is required
* An order can't be cancelled if an invoice was generated

# Class
celmarket\Orders\OrdersStatus

# Method
cancelOrder

# API
* method: orders
* action: cancelOrder
 
# Parameters
* order = order's id
* reason = reason for cancelling
  * must have at least one character other than space

# Response
An object with the following attributes
* success = 1 -> successfully deleted

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Orders/5.cancelOrder.php](https://github.com/celdotro/marketplace_examples/blob/master/Orders/5.cancelOrder.php)

# Example - JSON
```JSON
{
  "request": {
   "order": 1,
   "reason": "X" 
  },
  
  "response": {
    "success": 1
  }
}
```