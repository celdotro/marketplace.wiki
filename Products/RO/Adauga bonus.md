# Despre
* Adauga bonusuri pentru produsele deja aprobate

# Clasa
celmarket\Products\ProductsBonus

# Metoda
addBonus

# API
* metoda: products
* actiune: addBonus
 
# Parametri
* model = modelul produslui
* bonus = array cu modelele bonusurilor -> array
  * (element din array) = modelul produslui dat ca bonus

# Raspuns
Un obiect cu urmatoarele atribute
* success = 1 -> adaugarea a fost efectuata cu succes
  
# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Products/4.addBonus.php](https://github.com/celdotro/marketplace_examples/blob/master/Products/4.addBonus.php)

# Exemplu - JSON
```JSON
{
  "request": {
   "model": "X",
   "bonus":[
    "x"
   ] 
  },
  
  "response": {
    "success": 1
  }
}
```