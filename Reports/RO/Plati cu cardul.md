# Despre
* Preia datele agregate lunar ale platilor cu cardul

# Clasa
celmarket\Reports\FinancialReports

# Metoda
cardPayments

# API
* metoda: reports
* actiune: cardPayments
 
# Parametri
* dateMin = data minima
* dateMax = data maxima

# Raspuns
Un obiect cu urmatoarele atribute
* monthlyReports = datele agregate pe fiecare luna din interval -> obiect 
  * (atribut al obiectului) = datele agregate pe o anumita luna din interval 
    * (numele atributului) = anul si luna (format AAAALL)
    * (valoarea atributului) = detaliile platilor -> obiect
      * toPay = suma de platit catre afiliat
      * paid = suma platita afiliatului
      * remainder = restul
      * month = anul si luna raportului (format AAAALL)
      * paymentDate = data platii

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Reports/1.cardPayments.php](https://github.com/celdotro/marketplace_examples/blob/master/Reports/1.cardPayments.php)

# Exemplu - JSON
```JSON
{
  "request": {
   "dateMin": "01-01-2018",
   "dateMax": "01-01-2018" 
  },
  
  "response": {
    "monthlyReports": {
      "201801": {
        "toPay": 0,
        "paid": 0,
        "paymentDate": "01-01-2018",
        "remainder": 0,
        "month": "201801"
      }
    }
  }
}
```