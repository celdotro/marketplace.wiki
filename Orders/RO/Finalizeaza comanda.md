# Despre
Finalizeaza o comanda

# Clasa
celmarket\Orders\OrdersStatus

# Metoda
finishOrder

# API
* metoda: orders
* actiune: finishOrder
 
# Parametri
* orders_id = ID-ul comenzii

# Raspuns
Un obiect cu urmatoarele atribute
* success = 1 => operatiunea a fost executata cu succes 

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Orders/25.finishOrder.php](https://github.com/celdotro/marketplace_examples/blob/master/Orders/25.finishOrder.php)

# Exemplu - JSON
```JSON
{
  "request": {
   "orders_id": 1 
  },
  
  "response": {
    "success": 1
  }
}
```