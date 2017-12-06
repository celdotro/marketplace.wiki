# About
* Imports a new invoice
* If there are out of stock products, the invoice cannot be generated

# Class
celmarket\Invoices\InvoicesData

# Method
importInvoice

# Parameters
* orders_id = order's id
* serie = invoice's series
* nr = invoice's number

# Response
An object with the following attributes
* success = 1 - operation was successfully executed

# Example
> [https://github.com/celdotro/marketplace_examples/blob/master/Invoices/1.importInvoice.php](https://github.com/celdotro/marketplace_examples/blob/master/Invoices/1.importInvoice.php)