# About
* Lists all statuses an order can have

# Class
celmarket\Orders\OrdersStatus

# Method
listStatuses

# API
* method: orders
* action: listStatuses
 
# Parameters
* (none)

# Response
An object with the following attributes
  * (attribute) -> status
    * status = status' ID
    * status_nume = status' name
    * frontend_visible = visible in frontend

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
    "status_nume": "X",
    "frontend_visible": "X"
   } 
  }
}
```