# Despre
* Descarca borderoul in format PDF

# Clasa
celmarket\Payments\PaymentsReports

# Metoda
downloadSummaryPDF

# API
* metoda: Commissions
* actiune: downloadPDFBorderou

# Parametri
* borderou = ID-ul borderoului

# Raspuns
Un obiect cu urmatoarele atribute
* status = statusul cererii
* data = fisierul pdf al borderoului encodat in base64

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Payments/10.downloadSummaryXlsx.php](https://github.com/celdotro/marketplace_examples/blob/master/Payments/10.downloadSummaryXlsx.php)

# Exemplu - JSON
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