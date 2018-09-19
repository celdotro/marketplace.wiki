# About
* Download XLSX format summary

# Class
celmarket\Payments\PaymentsReports

# Method
downloadSummaryXlsx

# API
* method: Commissions
* action: downloadXLSBorderou

# Parameters
* borderou = summary's ID

# Response
An object with the following attributes
* base64 encoded summary's xlsx file

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Payments/10.downloadSummaryXlsx.php](https://github.com/celdotro/marketplace_examples/blob/master/Payments/10.downloadSummaryXlsx.php)

# Example - JSON
```JSON
{
  "request": {
    "borderou": 1
  },
  
  "response": 
    "X"
  
}
```