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