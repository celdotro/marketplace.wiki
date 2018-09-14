# Despre
* Preia informatii aferente platilor lunare cu cardul

# Clasa
celmarket\Payments\PaymentsReports

# Metoda
getCardPayments

# API
* method: commissions
* action: getCardOrdersByMonth

# Parametri
* month = luna (formatul trebuie sa fie MM/YYYY, unde MM reprezinta luna, iar YYYY anul)

# Raspuns
Un obiect cu urmatoarele atribute
* orders = comenzi -> array
  * (element din array) = comanda -> obiect
    * orders_id = ID-ul comenzii
    * status = statusul comenzii
    * nr_fact = numarul facturii
    * serie = seria facturii
    * id_borderou = ID-ul borderoului
    * customers_name = numele clientului
    * order_total = totalul comenzii
* total = totalul comenzilor

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Payments/1.getCardPayments.php](https://github.com/celdotro/marketplace_examples/blob/master/Payments/1.getCardPayments.php)

# Exemplu - JSON
```JSON
{
"request": {
  "month": "X"
},

"response": {
  "orders": [
    {
      "orders_id": 1,
      "status": 1,
      "nr_fact": 1,
      "serie": "X",
      "id_borderou": 1,
      "customers_name": "X",
      "order_total": 1
    },
    "total": 1
  ]
}
}
```