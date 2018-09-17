# Despre
* Respinge comanda

# Clasa
celmarket\Payments\PaymentsReports

# Metoda
rejectOrder

# API
* metoda: Commission
* actiune: rejectOrder

# Parametri
* oid = ID-ul comenzii
* borderou = ID-ul borderoului
* reason = motivul respingerii

# Raspuns
Un obiect cu urmatoarele atribute

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Payments/7.rejectOrder.php](https://github.com/celdotro/marketplace_examples/blob/master/Payments/7.rejectOrder.php)

# Exemplu - JSON
```JSON
{
  "request": {
    "oid": 1,
    "borderou": 1,
    "reason": "X"
  },
  
  "response": {
  }
}
```