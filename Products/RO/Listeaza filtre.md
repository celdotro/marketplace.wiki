# Despre
* Listeaza filtrele disponibile si datele acestora dupa ce au fost corelate

# Clasa
celmarket\Products\ProductsList

# Metoda
listFilters

# API
* metoda: products
* actiune: listFilters
 
# Parametri
* filters = filtrele aplicate -> obiect de tip JSON
  * keyword = denumirea produsului
  * manufacturer = array cu numele producatorilor -> array
    * (element din array) = numele unui producator
  * status = array cu statusurile dorite -> array
    * (element din array) = status (valorile posibile sunt 0 si 1)
  * categories_id = array cu ID-urile categoriilor -> array
    * (element din array) = ID-ul unei categorii

# Raspuns
Un obiect cu urmatoarele atribute
* categories = array cu categoriile disponibile -> array
  * (element din array) = categorie -> obiect
    * cid = ID-ul categoriei
    * name = denumirea categoriei
    * count = numarul de produse care corespund filtrelor din categoria curenta
* manufacturers = array cu producatorii disponibili -> array
  * (element din array) = producator -> obiect
    * mid = ID-ul producatorului
    * name = denumirea producatorului
    * count = numarul de produse care corespund filtrelor pentru producatorul curent
* status = array cu statusurile disponibile -> array
  * (element din array) = status -> obiect
    * sid = ID-ul statusului - statusuri disponibile: 0 si 1
    * count = numarul de produse care corespund filtrelor pentru statusul curent
* promo = array cu produsele promotionale disponibile -> array
  * (element din array) = produs promotional
  
# Exemplu - PHP
[https://github.com/celdotro/marketplace_examples/blob/master/Products/10.listFilters.php](https://github.com/celdotro/marketplace_examples/blob/master/Products/10.listFilters.php)

# Exemplu - JSON
```JSON
{
  "request": {
   "filters": [
    {
      "keyword": "X",
      "manufacturer": [
        "X"
      ],
      "status": [
        1
      ],
      "categories_id": [
        "X"
      ]
    }
   ] 
  },
  
  "response": {
    "categories": [
      {
        "cid": 1,
        "name": "X",
        "count": 1
      }
    ],
    "manufacturers": [
      { 
        "mid": 1,
        "name": "X",
        "count": 1
      }
    ],
    "status": [
      {
        "sid": 0,
        "count": 0
      }
    ],
    "promo": [  ]
  }
}
```