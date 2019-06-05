# Despre
* Marcheaza o comanda ca fiind disputata

# Clasa
celmarket\Orders\OrdersUpdate

# Metoda
makeOrderDisputed

# API
* metoda: orders
* actiune: makeOrderDisputed

# Parametri
* order_id = id-ul comenzii

# Raspuns
Un obiect cu urmatoarele atribute
* success = 1 -> operatiunea a fost efectuata cu succes

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Orders/34.makeOrderDisputed.php](https://github.com/celdotro/marketplace_examples/blob/master/Orders/34.makeOrderDisputed.php)

# Exemplu - JSON
```JSON
{
  "request": {
    "order_id": 1
  },
  
  "response": {
    "success": 1
  }
}
```