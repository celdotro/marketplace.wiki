# Despre
* Listeaza bonusurile unui produs

# Clasa
celmarket\Products\ProductsBonus

# Metoda
getBonus

# API
* metoda: products
* actiune: getBonus
 
# Parametri
* model = modelul produslui

# Raspuns
Un obiect cu urmatoarele atribute
* (array) = bonusuri
  * (element din array) = bonus -> array
    * products_name = numele produsului
    * products_model = modelul produsului
  
# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Products/5.getBonus.php](https://github.com/celdotro/marketplace_examples/blob/master/Products/5.getBonus.php)

# Exemplu - JSON
```JSON
{
  "request": {
   "model": "X" 
  },
  
  "response": {
    "0": {
      "products_name": "X",
      "products_model": "X"
    }
  }
}
```