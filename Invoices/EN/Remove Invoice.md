# About
* Removes an invoice
* An invoice cannot be removed if there is an AWB for its order

# Class
celmarket\Invoices\InvoicesRemove

# Method
removeInvoice

# Parameters
* order = order's id

# Response
An object with the following attributes
* success = 1 -> successfully deleted an invoice

# Example
> [https://github.com/celdotro/marketplace_examples/blob/master/Invoices/3.removeInvoice.php](https://github.com/celdotro/marketplace_examples/blob/master/Invoices/3.removeInvoice.php)