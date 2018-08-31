# About
Printing an AWB is done by sending the order's ID to the API method.

# Class
celmarket\AWB\AWBInfo

# Method
printAwb

# API
* method: orders
* action: printAwb
 
# Parameters
* cmd = order's ID

# Response
Base64 encoded PDF document.

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/AWB/3.printAwb.php](https://github.com/celdotro/marketplace_examples/blob/master/AWB/3.printAwb.php)

# Example - JSON
```JSON
{
  "request": {
   "cmd": 1 
  },
  
  "response": {
    "X"
  }
}
```