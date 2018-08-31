# About
* Retrieves aggregate monthly reports of card payments

# Class
celmarket\Reports\FinancialReports

# Method
cardPayments

# API
* method: reports
* action: cardPayments
 
# Parameters
* dateMin = minimum date
* dateMax = maximum date

# Response
An object with the following attributes
* monthlyReports = aggregated data for each month of the specified interval -> object
  * (object's attribute) = aggregated data for a month of the specified interval 
    * (attribute's name) = year and month (YYYYMM format)
    * (attribute's value) = payment details -> object
      * toPay = sum to be paid to the affiliate
      * paid = sum already paid to the affiliate
      * remainder = remainder sum
      * month = year and month of the report (YYYYMM format)
      * paymentDate = date of payment

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Reports/1.cardPayments.php](https://github.com/celdotro/marketplace_examples/blob/master/Reports/1.cardPayments.php)

# Example - JSON
```JSON
{
  "request": {
   "dateMin": "01-01-2018",
   "dateMax": "01-01-2018" 
  },
  
  "response": {
    "monthlyReports": {
      "201801": {
        "toPay": 0,
        "paid": 0,
        "paymentDate": "01-01-2018",
        "remainder": 0,
        "month": "201801"
      }
    }
  }
}
```