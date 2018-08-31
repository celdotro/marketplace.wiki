# Despre
* Preia produsele live pe categorii

# Clasa
celmarket\Products\ProductsList

# Metoda
getLiveProductsCategory

# API
* metoda: products
* actiune: getLiveProductsCategory
 
# Parametri
* (niciun parametru)

# Raspuns
Un obiect cu urmatoarele atribute
* categories = arborele de categorii => array
   * (element din array) = categorie de prim nivel
      * cheie = nume
      * valoare = subcategorii => obiect
         * nume = ID-ul categoriei
         * valoare = denumirea categoriei
* exception = categorii exceptionale => array
   * (element din array) = categorie

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Products/14.getLiveProductsCategory.php](https://github.com/celdotro/marketplace_examples/blob/master/Products/14.getLiveProductsCategory.php)

# Exemplu - JSON
```JSON
{
  "request": {
    
  },
  
  "response": {
    "categories": [
      "X"
    ],
    "exception": [
      "X"
    ]
  }
}
```