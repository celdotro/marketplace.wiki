# About
* Submits a custom date for order finishing

# Class
celmarket\Orders\OrdersUpdate

# Method
changeFinishingDate

# API
* method: orders
* action: changeFinishingDate

# Parameters
* orders_id = order's ID
* date = finishing date

# Response
An object with the following attributes
* success = 1 -> operation was successfully executed

# Example - PHP

# Example - JSON
```JSON
{
  "request": {
    "orders_id" : 1,
    "date" : "X"
  },
  
  "response": {
    "success" : 1
  }
}
```