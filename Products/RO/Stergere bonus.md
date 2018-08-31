# Despre
* Sterge bonusurile produselor

# Clasa
celmarket\Products\ProductsBonus

# Metoda
deleteBonus

# API
* metoda: products
* actiune: deleteBonus
 
# Parametri
* model = modelul produslui
* bonus = array cu modelele bonusurilor -> array
  * (element din array) = modelul produslui dat ca bonus

# Raspuns
Un obiect cu urmatoarele atribute
* success = 1 -> stergerea a fost efectuata cu succes
  
# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Products/6.deleteBonus.php](https://github.com/celdotro/marketplace_examples/blob/master/Products/6.deleteBonus.php)

# Exemplu - JSON
```JSON
{
  "request": {
   "model": "X",
   "bonus": [
    "X"
   ] 
  },
  
  "response": {
    "success": 1
  }
}
```