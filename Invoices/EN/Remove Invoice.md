# About
* Removes an invoice

# Class
celmarket\Invoices\InvoicesData

# Method
removeInvoice

# API
* method: orders
* action: removeInvoice
 
# Parameters
* orders_id = order's id

# Response
An object with the following attributes
* success = 1 -> successfully deleted an invoice

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Invoices/2.removeInvoice.php](https://github.com/celdotro/marketplace_examples/blob/master/Invoices/2.removeInvoice.php)

# Example - JSON
```JSON
{
  "request": {
   "orders_id": 1 
  },
  
  "response": {
    "success": 1
  }
}
```