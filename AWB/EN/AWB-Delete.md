# About
Removing an existing AWB attached to an order can be done by supplying the order's ID to the deletion method

# Class
celmarket\AWB\AWBDelete

# Method
deleteAwb

# API
* method: orders
* action: deleteAwb
 
# Parameters
* cmd = order's ID

# Response
An object with the following attributes
* success = 1 -> operation was successfully executed

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/AWB/2.deleteAwb.php](https://github.com/celdotro/marketplace_examples/blob/master/AWB/2.deleteAwb.php)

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