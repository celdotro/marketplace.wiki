# About
* Prints an invoice

# Class
celmarket\Invoices\InvoicesPrint

# Method
printInvoice

# Parameters
* order = order's id
* skip_check = false -> checks the stock and only prints an invoice if all products are available, true -> prints an invoice directly without checking the products' stock

# Response
A PDF document encoded in base64

# Example
> [https://github.com/celdotro/marketplace_examples/blob/master/Invoices/2.printInvoice.php](https://github.com/celdotro/marketplace_examples/blob/master/Invoices/2.printInvoice.php)