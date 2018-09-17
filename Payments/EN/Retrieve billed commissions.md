# About
* Retrieve billed commissions

# Class
celmarket\Payments\PaymentsReports

# Method
getBilledCommissions

# API
* method: Commissions
* action: getComisioaneFacturate

# Parameters
* month = month

# Response
An object with the following attributes
* orders = orders -> object
  * (attribute) = month (formatted as MM-YYYY, where MM is the 2 digits month and YYYY is the 4 digits year) -> object
    * (attribute) = order -> object
      * isStorno = if the invoice is storno
      * total = total
      * totalCom = order's total
      * cardPayment = card payment
      * products = products -> array
        * (arrayelement) = product -> object
          * returnedQty = returned quantity
          * tva = VAT percentage
          * pretf = price without VAT
          * price = price
          * topay = amount to be paid to the affiliate
          * name = product's name
          * qty = product's quantity
          * model = product's model
          * comision = commission
          * valoareComision = commission's value
          * isRetur = whether the order was returned
          * customer = client
      * date = date
      * aprobat = approved
      * respins = rejected
      * exclus = excluded
* allReady = everything is ready
* invoice = invoice
* totalToPay = total amount to pay
* totalCommissions = total commissions
* currentTVA = current VAT percentage
* month = month (formatted as MM/YYYY where MM is the 2 digits month and YYYY is the 4 digits year)
* borderou = summary's number
* cardPay = whether it is paid by card
* lastMonth = last month

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Payments/5.getBilledCommissions.php](https://github.com/celdotro/marketplace_examples/blob/master/Payments/5.getBilledCommissions.php)

# Example - JSON
```JSON
{
  "request": {
    "month": "X"
  },
  
  "response": {
    "orders": {
      "1": {
        "isStorno": "",
        "total": 1,
        "totalCom": 1,
        "oid": 1,
        "cardPayment": 0,
        "products": [
          {
            "returnedQty": 0,
            "tva": 1,
            "pretf": 1,
            "price": 1,
            "topay": 1,
            "name": "X",
            "qty": 1,
            "model": "X",
            "comision": 1,
            "valoareComision": 1,
            "isRetur": 0,
            "customer": "X"
          }
        ],
        "date": "X",
        "aprobat": 0,
        "respins": 0,
        "exclus": 0
      }
    },
    "allReady": 1,
    "invoice": 0,
    "totalToPay": 1,
    "totalComissions": 1,
    "currentTVA": 1,
    "month": "X",
    "borderou": 1,
    "cardPay": 0,
    "lastMonth": "X"
  }
}
```