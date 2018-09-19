# Despre
* Descarca borderoul in format XLSX

# Clasa
celmarket\Payments\PaymentsReports

# Metoda
downloadSummaryXlsx

# API
* metoda: Commissions
* actiune: downloadXLSBorderou

# Parametri
* borderou = ID-ul borderoului

# Raspuns
Un obiect cu urmatoarele atribute
* fisierul xlsx al borderoului encodat in base64

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Payments/10.downloadSummaryXlsx.php](https://github.com/celdotro/marketplace_examples/blob/master/Payments/10.downloadSummaryXlsx.php)

# Exemplu - JSON
```JSON
{
  "request": {
    "borderou": 1
  },
  
  "response": 
    "X"
  
}
```