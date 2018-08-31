# Despre
* Listeaza produsele live dintr-o categorie precizata prin parametru
* Produsele apartin Corsar Online sau altor afiliatia
* Numarul maxim de produse preluate este 50

# Clasa
celmarket\Products\ProductsList

# Metoda
getLiveProductsFromCategory

# API
* metoda: products
* actiune: getLiveProductsFromCategory
 
# Parametri
(Parametrii scrisi cu caractere aldine sunt obligatorii)
* **category** = categoria selectata
* start = pozitia de inceput
* limit = limita maxima
* keyword = parte a numelui produsului

# Raspuns
Un obiect cu urmatoarele atribute
* product_list = lista de produse -> array
    * (element din array) = produs -> obiect
        * products_model = modelul produslui
        * products_name = numele produsului
        * pret_f = pretul practicat de furnizorul principal
        * manufacturers_name = numele producatorului
* product_count = numarul de produse (optional - listat numai daca se incepe de la 0)

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Products/12.getLiveProductsFromCategory.php](https://github.com/celdotro/marketplace_examples/blob/master/Products/12.getLiveProductsFromCategory.php)

# Exemplu - JSON
```JSON
{
  "request": {
   "category": 1,
   "start": 0,
   "limit": 1,
   "keyword": "X" 
  },
  
  "response": {
    "product_list": [
      {
        "products_model": "X",
        "products_name": "X",
        "pret_f":  1,
        "manufacturers_name": "X"
      }
    ],
    "product_count": 1
  }
}
```