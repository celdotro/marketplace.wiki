# About
Returns information about an AWB's status

# Class
celmarket\AWB\AWBInfo

# Method
statusAwb

# API
* method: orders
* action: statusAwb
 
# Parameters
* cmd = order's number

# Response
An object with the following attributes
* id = AWB status' ID
* msg = returned message

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/AWB/4.statusAwb.php](https://github.com/celdotro/marketplace_examples/blob/master/AWB/4.statusAwb.php)

# Example - JSON
```JSON
{
  "request": {
   "cmd": 1 
  },
  
  "response": {
    "id": 1,
    "msg": "X"
  }
}
```