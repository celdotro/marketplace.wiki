# About
* Add order observations

# Class
celmarket\Orders\OrdersData

# Method
addOrderObservations

# API
* method: orders
* action: addOrderObservations
 
# Parameters
* orders_id = order's ID
* observations = observations

# Response
An object with the following attributes
* success = 1 -> operation was successfully executed

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Orders/16.addOrderObservations.php](https://github.com/celdotro/marketplace_examples/blob/master/Orders/16.addOrderObservations.php)

# Example - JSON
```JSON
{
  "request": {
   "orders_id": 1,
   "observations": "X" 
  },
  
  "response": {
    "success": 1
  }
}
```