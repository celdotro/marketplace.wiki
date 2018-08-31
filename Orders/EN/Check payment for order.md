# About
Checks if the payment was made for a specific order

# Class
celmarket\Orders\OrdersData

# Method
checkPaymentForOrder

# API
* method: orders
* action: checkPaymentForOrder
 
# Parameters
* order_id = order's ID

# Response
An object with the following attributes
* hasPaid = payment's status
  * 1 = has paid in full
  * 0 = hasn't paid in full

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Orders/11.checkPaymentForOrder.php](https://github.com/celdotro/marketplace_examples/blob/master/Orders/11.checkPaymentForOrder.php)

# Example - JSON
```JSON
{
  "request": {
   "order_id": 1 
  },
  
  "response": {
    "hasPaid": 0
  }
}
```