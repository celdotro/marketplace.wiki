# Despre
* Preia comisioanele nefacturate

# Clasa
celmarket\Payments\PaymentsReports

# Metoda
getUnbilledCommissions

# API
* method: Commissions
* action: getComosioaneNefacturate

# Parametri
* (niciun parametru)

# Raspuns
Un obiect cu urmatoarele atribute
* orders = comenzi -> obiect
  * (atribut al obiectului) = luna (format MM-YYYY, unde MM reprezinta luna cu 2 cifre, iar YYYY anul cu 4 cifre) -> obiect
    * (atribut al obiectului) = comanda -> obiect
      * total = totalul comenzii
      * cardPayment = plata cu cardul
      * products = produsele -> array
        * (element din array) = produs
          * tva = valoarea procentuala TVA-ului
          * price = pretul
          * topay = ramas de platit
          * name = numele produsului
          * qty = cantitatea produsului
          * model = modelul produsului
          * comision = comisionul produsului
          * valoareComision = valoarea absoluta a comisionului
      * date = data comenzii
* totalToPay = totalul de plata
* totalComissions = totalul comisioanelor
* currentTVA = valoarea procentuala curenta a TVA-ului
* cardPay = platit cu cardul

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Payments/4.getUnbilledCommissions.php](https://github.com/celdotro/marketplace_examples/blob/master/Payments/4.getUnbilledCommissions.php)

# Exemplu - JSON
```JSON
{
  "request": {
    
  },
  
  "response": {
    "orders": {
      "X": {
        "1": {
          "tva": 1,
          "price": 1,
          "topay": 1,
          "name": "X",
          "qty": 1,
          "model": "X",
          "comision": 1,
          "valoareComision": 1
        }
      }
    },
    "totalToPay": 1,
    "totalComissions": 1,
    "currentTVA": 1,
    "cardPay": 0
  }
}
```