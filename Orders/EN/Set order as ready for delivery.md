# About
Set an order as ready for delivery

# Class
celmarket\Orders\OrdersStatus

# Method
setReadyForDelivery

# API
* method: orders
* action:  setReadyForDelivery
 
# Parameters
* cmd = order's number

# Response
An object with the following attributes
* success = 1 - operation was successfully executed

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Orders/15.setReadyForDelivery.php](https://github.com/celdotro/marketplace_examples/blob/master/Orders/15.setReadyForDelivery.php)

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