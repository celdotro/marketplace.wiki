# About
* Generates a new invoice
* If there are out of stock products, the invoice cannot be generated

# Class
celmarket\Invoices\InvoicesData

# Method
generateInvoice

# Parameters
* orders_id = order's id
* serie = invoice's series
* nr = invoice's numbeer

# Response
An object with the following attributes
* success = 1 - operation was successfully executed

# Example
> [https://github.com/celdotro/marketplace_examples/blob/master/Invoices/1.setInvoicesData.php](https://github.com/celdotro/marketplace_examples/blob/master/Invoices/1.setInvoicesData.php)