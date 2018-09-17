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