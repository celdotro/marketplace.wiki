# Despre
* Adauga o familie de produse

# Clasa
celmarket\Products\ProductsUpdate

# Metoda
addProductsFamily

# API
* metoda: products
* actiune: addProductsFamily

# Parametri
* name = numele familiei
* id = ID-ul familiei
* characts = caracteristicile familiei ca string JSON

# Raspuns
Un obiect cu urmatoarele atribute
* success = 1 -> operatiunea a fost executata cu succes

# Exemplu - PHP

# Exemplu - JSON
```JSON
{
  "request": {
    "name": "X",
    "id": 1,
    "characts": "X"
  },
  
  "response": {
    "success": 1
  }
}
```