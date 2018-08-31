# Despre
* Marcheaza un produs pentru retur

# Clasa
celmarket\Orders\OrdersUpdate

# Metoda
returProduct

# API
* metoda: orders
* actiune: returProduct
 
# Parametri
* orderId = ID-ul comenzii
* reason = motivul
* model = modelul produsului

# Raspuns
Un obiect cu urmatoarele atribute
* status = 1, operatiunea a fost executata cu succes

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Orders/28.returProduct.php](https://github.com/celdotro/marketplace_examples/blob/master/Orders/28.returProduct.php)

# Exemplu - JSON
```JSON
{
  "request": {
   "orderId": 1,
   "reason": "X",
   "model": "X" 
  },
  
  "response": {
    "status": 1
  }
}
```