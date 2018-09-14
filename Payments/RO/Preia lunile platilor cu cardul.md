# Despre
* Preia lunile aferente platilor cu cardul

# Clasa
celmarket\Payments\PaymentsReports

# Metoda
getCardPaymentMonths

# API
* method: Commissions
* action: getCardPaymentMonths

# Parametri
* (niciun parametru)

# Raspuns
Un obiect cu urmatoarele atribute
* (atribut al obiectului) = luna
  * (denumirea atributului) = numar de ordine
  * (valoarea atributului) = luna (format MM/YYYY, unde MM reprezinta luna, iar YYYY anul)

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Payments/2.getCardPaymentMonths.php](https://github.com/celdotro/marketplace_examples/blob/master/Payments/2.getCardPaymentMonths.php)

# Exemplu - JSON
```JSON
{
  "request": {
    "dummy": 1
  },
  
  "response": {
    0: "X"
  }
}
```