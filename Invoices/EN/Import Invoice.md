# About
* Imports a new invoice
* If there are out of stock products, the invoice cannot be imported

# Class
celmarket\Invoices\InvoicesData - deprecated

celmarket\Orders\OrdersUpdate
# Method
importInvoice

# API
* method: orders
* action: importInvoice
 
# Parameters
* orders_id = order's id
* serie = invoice's series
* nr = invoice's number

# Response
An object with the following attributes
* status = 1 - operation was successfully executed

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Orders/16.importInvoice.php](https://github.com/celdotro/marketplace_examples/blob/master/Orders/16.importInvoice.php)

# Example - JSON
```JSON
{
  "request": {
   "orders_id": 1,
   "serie": "X",
   "nr": 1 
  },
  
  "response": {
    "status": 1
  }
}
```