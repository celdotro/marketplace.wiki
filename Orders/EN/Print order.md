# About
* Returns a PDF with the order's details

# Class
celmarket\Orders\OrdersData

# Method
printOrder

# API
* method: orders
* action: printOrder
 
# Parameters
* orders_id = order's ID

# Response
An object with the following attributes
* pdf = a PDF file with the order's details encoded in base 64

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Orders/26.printOrder.php](https://github.com/celdotro/marketplace_examples/blob/master/Orders/26.printOrder.php)

# Example - JSON
```JSON
{
  "request": {
   "orders_id": 1 
  },
  
  "response": {
    "pdf": "X"
  }
}
```