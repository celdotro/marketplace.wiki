# About
* Send a notification in order to ask for an invoice to be removed

# Class
celmarket\Email\EmailOrder

# Method
notifyInvoiceRemoval

# API
* method: email
* action: notifyInvoiceRemoval
 
# Parameters
* orders_id = order's ID
* reason = removal reason

# Response
An object with the following attributes
* success = 1 => operation was successfully completed

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Email/14.notifyInvoiceRemoval.php](https://github.com/celdotro/marketplace_examples/blob/master/Email/14.notifyInvoiceRemoval.php)

# Example - JSON
```JSON
{
  "request": {
   "orders_id": 1,
   "reason": "X" 
  },
  
  "response": {
    "success": 1
  }
}
```