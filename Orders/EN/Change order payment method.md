# About
Change an order's payment method

# Class
celmarket\Orders\OrdersUpdate

# Method
changeOrderPaymentMethod

# API
* method: orders
* action: changeOrderPaymentMethod
 
# Parameters
* order = order's ID
* paymentMethod = payment method
* paidSum = paid sum

# Response
An object with the following attributes
* success = 1 -> operation was successfully executed

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Orders/24.ChangeOrderPaymentMethod.php](https://github.com/celdotro/marketplace_examples/blob/master/Orders/24.ChangeOrderPaymentMethod.php)

# Example - JSON
```JSON
{
  "request": {
   "order": 1,
   "paymentMethod": "X",
   "paidSum": 0 
  },
  
  "response": {
    "success": 1
  }
}
```