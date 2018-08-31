# About
* Lists the statuses that can be used for cancelling an order

# Class
celmarket\Orders\OrdersStatus

# Method
listCancellingStatuses

# API
* method: orders
* action: listCancellingStatuses
 
# Parameters
(no parameters)

# Response
An object with the following attributes
* list of statuses -> array
  * (array element) = cancelling status
    * id = status ID
    * value = status value

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Orders/10.listCancellingReasons.php](https://github.com/celdotro/marketplace_examples/blob/master/Orders/10.listCancellingReasons.php)

# Example - JSON
```JSON
{
  "request": {
    
  },
  
  "response": {
    "1": {
      "id": 1,
      "value": "X"
    }
  }
}
```