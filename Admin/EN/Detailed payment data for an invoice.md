# About
Returns data about payments done by Corsar Online to an affiliate for a specific invoice and order

# Class
celmarket\Admin\AdminPayments

# Method
showPayments

# Parameters
* numInvoice = invoice's number
* numOrder = order's number

# Response
An object with the following attributes
* payments = payments made -> array
  * (array element) = payment -> obiect
    * data = payment's date
    * suma = payment's amount
* invoiceValue = invoice's value
* paidAmount = total paid amount
* unpaidAmount = amount that remains to be paid

# Example
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/2.showPayments.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/2.showPayments.php)