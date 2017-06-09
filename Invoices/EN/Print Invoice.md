# About
* Prints an invoice

# Parameters
* order = order's id
* check = true -> checks the stock and only prints an invoice if all products are available, false -> prints an invoice directly without checking the products' stock

# Response
A PDF document encoded in base64

# Example
> [https://github.com/celdotro/marketplace_examples/blob/master/Invoices/2.printInvoice.php](https://github.com/celdotro/marketplace_examples/blob/master/Invoices/2.printInvoice.php)