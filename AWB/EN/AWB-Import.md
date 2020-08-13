# About
* Add an AWB for a specific order

# Class
celmarket\Orders\OrdersAWB

# Method
setAwb

# API
* method: orders
* action: generateAwb
 
# Parameters
* orders_id = order's ID
* courier_id = courier ID
* awb_number = AWB number

# Response
An object with the following attributes
* success = 1 or 0
* awb_number = AWB number

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/AWB/1.importAWB.php](https://github.com/celdotro/marketplace_examples/blob/master/AWB/1.importAWB.php)

# Example - JSON
```JSON
{
    "request": {
        "manual": true,
        "orders_id": 1,
        "courier_id": 1,
        "awb_number": "123456789"
    },
  
    "response": {
        "success": 1,
        "awb_number": "123456789"
    }
}
```