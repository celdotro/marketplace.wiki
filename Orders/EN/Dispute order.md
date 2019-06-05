# About
* Mark an order as disputed

# Class
celmarket\Orders\OrdersUpdate

# Method
makeOrderDisputed

# API
* method: orders
* action: makeOrderDisputed

# Parameters
* order_id = order's ID

# Response
An object with the following attributes
* success = 1 -> operation was successfully executed

# Example - PHP

# Example - JSON
```JSON
{
  "request": {
    "order_id": 1
  },
  
  "response": {
    "success": 1
  }
}
```