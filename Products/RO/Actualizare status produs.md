# Despre
* Actualizeaza statusul unui produs

# Clasa
celmarket\Products\ProductsUpdate

# Metoda
updateStatus

# API
* metoda: products
* actiune: updateStatus
 
# Parametri
* model = modelul produsului
* status = noul status

# Raspuns
Un obiect cu urmatoarele atribute
* status = 1 -> operatiunea a fost executata cu succes

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Products/16.updateStatus.php](https://github.com/celdotro/marketplace_examples/blob/master/Products/16.updateStatus.php)

# Exemplu - JSON
```JSON
{
  "request": {
   "model": "X",
   "status": 1 
  },
  
  "response": {
    "status": 1
  }
}
```