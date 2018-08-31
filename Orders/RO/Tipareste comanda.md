# Despre
* Returneaza un document PDF cu datele comenzii

# Clasa
celmarket\Orders\OrdersData

# Metoda
printOrder

# API
* metoda: orders
* actiune: printOrder
 
# Parametri
* orders_id = ID-ul comenzii

# Raspuns
Un obiect cu urmatoarele atribute
* pdf = PDF-ul comenzii encodat in base 64

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Orders/26.printOrder.php](https://github.com/celdotro/marketplace_examples/blob/master/Orders/26.printOrder.php)

# Exemplu - JSON
```JSON
{
  "request": {
   "orders_id": 1 
  },
  
  "response": {
    "pdf": "X"
  }
}
```