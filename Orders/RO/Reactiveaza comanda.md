# Despre
Reactiveaza o comanda anulata

# Clasa
celmarket\Orders\OrdersStatus

# Metoda
reactivateOrder

# API
* metoda: orders
* actiune: reactivateOrder
 
# Parametri
* cmd = numarul comenzii

# Raspuns
Un obiect cu urmatoarele atribute
* success = 1 -> operatiunea a fost efectuata cu succes

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Orders/12.reactivateOrder.php](https://github.com/celdotro/marketplace_examples/blob/master/Orders/12.reactivateOrder.php)

# Exemplu - JSON
```JSON
{
  "request": {
   "cmd": 1 
  },
  
  "response": {
    "success": 1
  }
}
```