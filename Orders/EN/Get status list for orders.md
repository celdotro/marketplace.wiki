# About
Retrieves the list of statuses for orders

# Class
celmarket\Orders\OrdersStatus

# Method
getOrderStatusList

# API
* method: orders
* action: getOrderStatusList
 
# Parameters
* (none)

# Response
An object with the following attributes
* (object's attribute) = a specific status
  * (name) = status ID
  * (value) = status name

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Orders/13.getOrderStatusList.php](https://github.com/celdotro/marketplace_examples/blob/master/Orders/13.getOrderStatusList.php)

# Example - JSON
```JSON
{
  "request": {
    
  },
  
  "response": {
   "1": "X"
  }
}
```