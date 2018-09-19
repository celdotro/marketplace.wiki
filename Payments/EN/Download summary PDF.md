# About
* Download PDF format summary

# Class
celmarket\Payments\PaymentsReports

# Method
downloadSummaryPDF

# API
* method: Commissions
* action: downloadPDFBorderou

# Parameters
* borderou = summary's ID

# Response
An object with the following attributes
* base64 encoded summary's pdf file

# Example - PHP

# Example - JSON
```JSON
{
  "request": {
    "borderou": 1
  },
  
  "response":{ 
    "status": 1,
    "data": "X"
  }
}
```