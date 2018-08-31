# Despre
Adauga o noua oferta unui produs existent

# Clasa
celmarket\Products\ProductsInsert

# Metoda
addOfferToExistingProduct

# API
* metoda: products
* actiune: addOfferToExistingProduct
 
# Parametri
* products_model = modelul produsului
* stoc = stocul produsului
* pret = pretul produsului

# Raspuns
Un obiect cu urmatoarele atribute
* success = 1 - operatiunea a fost executata cu succes

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Products/13.addOfferToExistingProduct.php](https://github.com/celdotro/marketplace_examples/blob/master/Products/13.addOfferToExistingProduct.php)

# Exemplu - JSON
```JSON
{
  "request": {
    "products_model": "",
    "stoc": 1,
    "pret": 1,
    "overridePrice": 1
  },
  
  "response": {
    "success": 1
  }
}
```