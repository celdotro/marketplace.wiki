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