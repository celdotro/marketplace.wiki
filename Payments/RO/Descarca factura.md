# Despre
* Descarca factura

# Clasa
celmarket\Payments\PaymentsReports

# Metoda
downloadInvoice

# API
* metoda: Commissions
* actiune: downloadInvoice

# Parametri
* borderou = ID-ul borderoului

# Raspuns
Un obiect cu urmatoarele atribute
* status = statusul facturii
* data = factura encodata in base64

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Payments/9.downloadInvoice.php](https://github.com/celdotro/marketplace_examples/blob/master/Payments/9.downloadInvoice.php)

# Exemplu - JSON
```JSON
{
  "request": {
    "borderou": 1
  },
  
  "response": {
    "status": 1,
    "data": "X"
  }
}
```