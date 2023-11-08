
# About
* Allows attaching an invoice to the order

# Class
celmarket\Invoices\InvoicesData

# Method
addOrderInvoice

# API
* method: orders
* action: addOrderInvoice
 
# Parameters
* oid = order ID (mandatory)
* series = invoice series (mandatory for providerId = 0)
* number = invoice number (mandatory for providerId = 0)
* file = invoice in binary format (mandatory for providerId = 0)
* providerId = billing service ID (optional, default = 0)


# Response
An object with the following attributes
* series = Invoice series
* number = Invoice number

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Invoices/2.removeInvoice.php](https://github.com/celdotro/marketplace_examples/blob/master/Invoices/2.removeInvoice.php)
# Postman Documentation
> [https://documenter.getpostman.com/view/7949575/UzBiQ8zj#29f791ae-bc11-4142-9c18-c6e567e8f850](https://documenter.getpostman.com/view/7949575/UzBiQ8zj#29f791ae-bc11-4142-9c18-c6e567e8f850)