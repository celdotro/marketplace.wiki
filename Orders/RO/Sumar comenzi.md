# Despre
* Returneaza un sumar al comenzilor pe un numar de zile specificat prin parametru

# Clasa
celmarket\Orders\OrdersSummary

# Metoda
getOrdersSummary

# API
* metoda: orders
* actiune: getOrdersSummary
 
# Parametri
* nrDays = numarul de zile din urma

# Raspuns
Un obiect cu urmatoarele atribute
* comenzi_noi = date despre noile comenzi -> obiect
  * nr = numarul total
  * valoare_totala = valoarea totala
* comenzi_intarziate = date despre comenzile intarizate -> obiect
  * nr = numarul total
  * valoare_totala = valoarea totala
* produse_neaprobate = date despre produsele neaprobate -> obiect
  * nr = numarul total
* produse_respinse = date despre produsele respinse -> obiect
  * nr = numarul total
* error = date despre eroarile intalnite
  * 0 = nicio eroare


# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Orders/1.getOrdersSummary.php](https://github.com/celdotro/marketplace_examples/blob/master/Orders/1.getOrdersSummary.php)

# Exemplu - JSON
```JSON
{
  "request": {
   "nrDays": 1 
  },
  
  "response": {
    "comenzi_noi":{
      "nr": 0,
      "valoare_totala": 0
    },
    "comenzi_intarziate":{
      "nr": 0,
      "valoare_totala": 0
    },
    "produse_neaprobate":{
      "nr": 0,
      "valoare_totala": 0
    },
    "produse_respinse":{
      "nr": 0,
      "valoare_totala": 0
    },
    "error": 0
  }
}
```