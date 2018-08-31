# About
Returns data about payments done by Corsar Online to an affiliate for a specific invoice and order

# Class
celmarket\Admin\AdminPayments

# Method
showPayments

# API
* method: admininfo
* action: showPayments
 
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

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/2.showPayments.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/2.showPayments.php)

# Example - JSON
```JSON
{
  "request": {
    "numInvoice": 1,
    "numOrder": 1
  },
  
  "response": {
    "payments": [
      "data": "01-01-2018",
      "suma": 1
    ],
    "invoiceValue": 1,
    "paidAmount": 1,
    "unpaidAmount": 1
  }
}
```