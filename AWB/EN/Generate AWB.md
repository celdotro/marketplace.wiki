# About
* Generate AWB

# Class
celmarket\AWB\AWBImport

# Method
generateAwb

# API
* method: orders
* action: generateAwb

# Parameters
* orders_id = order's ID
* idAddress = addresses ID

# Response
An object with the following attributes
*  awb = new AWB number

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/AWB/5.generateAwb.php](https://github.com/celdotro/marketplace_examples/blob/master/AWB/5.generateAwb.php)

# Example - JSON
```JSON
{
  "request": {
    "orders_id": 123,
    "idAddress": 123
  },
  
  "response": {
    "awb": 123
  }
}
```