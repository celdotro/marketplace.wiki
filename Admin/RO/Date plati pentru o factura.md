# Despre
Returneaza date despre platile efectuate de Corsar Online catre afiliat pentru o anumita factura si comanda

# Clasa
celmarket\Admin\AdminPayments

# Metoda
showPayments

# API
* metoda: admininfo
* actiune: showPayments
 
# Parametri
* numInvoice = numarul facturii
* numOrder = numarul comenzii

# Raspuns
Un obiect cu urmatoarele atribute
* payments = platile efectuate -> array
  * (element din array) = plata -> obiect
    * data = data platii
    * suma = suma platita
* invoiceValue = valoarea facturii
* paidAmount = totalul sumelor platite
* unpaidAmount = suma ramasa de plata

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/2.showPayments.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/2.showPayments.php)

# Exemplu - JSON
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