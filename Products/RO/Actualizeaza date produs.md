# Despre
* Actualizeaza datele unui produs
* Nu se pot actualiza pretf si pretlei in acelasi timp
* (pret_promo, start, end) formeaza un tuplu, asadar, daca un camp exista, restul, care nu sunt stocate inca in baza de date, sunt obligatorii

# Clasa
celmarket\Products\ProductsUpdate

# Metoda
saveProducts

# API
* metoda: products
* actiune: saveProducts
 
# Parametri
*Campurile scrise cu caractere aldine sunt obligatorii*  
  
* products = array cu produsele sub forma unui sub-array -> array
  * (element din array) = produs -> array
    * **model** = modelul produslui
    * pretf = pretul de furnizor (numai daca nu este specificat pretul in lei)
    * pretlei = pretul in lei (numai daca nu este specificat pretf)
    * moneda = numele monedei
      * USD = Dolar SUA
      * EUR = Euro
      * RON = Leu romanesc
      * lei = Leu romanesc
    * status = statusul produsului
    * pret_vechi = pretul vechi
    * pret_promo = pretul promotional (trebuie sa fie mai mare ca 0)
    * start = data de inceput a pretului special (mai mica decat end)
    * end = data de sfarsit a pretului special (mai mare ca start)
    * garantie = durata garantiei pentru persoanele fizice in luni
    * garantie_pj = durata garantiei pentru persoanele juridice in luni
    * data_minima = data minima de la care produsul este disponibil
    * stoc = stocul aferent produsului

# Raspuns
Un obiect cu urmatoarele atribute
* updated = produse actualizate -> array
  * (element din array) = modelul produsului
* notUpdated = produse nemodificate -> array
  * (element din array) = modelul produsului
* exceptions = produse care au aruncat exceptii -> array
  * (element din array) = modelul produsului
* error = produse care nu au ajuns pana la interogare -> array
  * (element din array) = modelul produsului

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Products/7.UpdateData.php](https://github.com/celdotro/marketplace_examples/blob/master/Products/7.UpdateData.php)

# Exemplu - JSON
```JSON
{
  "request": {
    "0": {
      "model": "X",
      "pretf": 1,
      "moneda": "X",
      "status": 1,
      "adaos": 1,
      "bonus": 1,
      "pret_vechi": 1,
      "pret_promo": 1,
      "start": "01-01-2018",
      "end": "01-01-2018",
      "hasTVA": true,
      "garantie": 1,
      "garantie_pj": 1,
      "data_minima": "01-01-2018",
      "stoc": 1
    },
    
    "1": {
          "model": "X",
          "pretlei": 1,
          "moneda": "X",
          "status": 1,
          "adaos": 1,
          "bonus": 1,
          "pret_vechi": 1,
          "pret_promo": 1,
          "start": "01-01-2018",
          "end": "01-01-2018",
          "hasTVA": true,
          "garantie": 1,
          "garantie_pj": 1,
          "data_minima": "01-01-2018",
          "stoc": 1
        }
  },
  
  "response": {
    "updated": [
      "X"
    ],
    "notUpdated": [
      "X"
    ],
    "exceptions": [
      "X"
    ],
    "error": [
      "X"
    ]
  }
}
```