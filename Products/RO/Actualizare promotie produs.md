# Despre
* Actualizeaza promotia unui produs

# Clasa
celmarket\Products\ProductsUpdate

# Metoda
updatePromotion

# API
* metoda: products
* actiune: updatePromotion
 
# Parametri
* model = modelul produsului
* promotie = noua promotie
  * 0 = normal
  * 1 = promotie
  * 2 = lichidare

# Raspuns
Un obiect cu urmatoarele atribute
* success = 1 -> operatiunea a fost executata cu succes

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Products/21.updatePromotion.php](https://github.com/celdotro/marketplace_examples/blob/master/Products/21.updatePromotion.php)

# Exemplu - JSON
```JSON
{
  "request": {
   "model": "X",
   "promotion": 0 
  },
  
  "response": {
    "success": 1
  }
}
```