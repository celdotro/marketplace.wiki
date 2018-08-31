# Despre
* Storneaza comanda

# Clasa
celmarket\Orders\OrdersStatus

# Metoda
stornareComanda

# API
* metoda: orders
* actiune: stornareComanda
 
# Parametri
* orders_id = ID-ul comenzii
* reason = motivul stornarii

# Raspuns
Un obiect cu urmatoarele atribute
* orders_id = ID-ul comenzii de storno

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Orders/18.stornareComanda.php](https://github.com/celdotro/marketplace_examples/blob/master/Orders/18.stornareComanda.php)

# Exemplu JSON
```JSON
{
  "request": {
   "orders_id": 1,
   "reason": "X" 
  },
  
  "response": {
    "orders_id": 1
  }
}
```