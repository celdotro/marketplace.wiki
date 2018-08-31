# About
* List order's product statuses

# Class
celmarket\Orders\OrdersStatus

# Method
listProductStatuses

# API
* method: orders
* action: listProductStatuses
 
# Parameters
* (none)

# Response
An object with the following attributes
* (attribute) -> status
  * status = status' ID
  * denumire = status name

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Orders/21.listOrderStatuses.php](https://github.com/celdotro/marketplace_examples/blob/master/Orders/21.listOrderStatuses.php)

# Example - JSON
```JSON
{
  "request": {
    
  },
  
  "response": {
   "1": {
    "status": 1,
    "denumire": "X"
   } 
  }
}
```