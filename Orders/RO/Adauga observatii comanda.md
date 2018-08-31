# Despre
* Adauga observatii comenzii

# Clasa
celmarket\Orders\OrdersData

# Metoda
addOrderObservations

# API
* metoda: orders
* actiune:  addOrderObservations
 
# Parametri
* orders_id = ID-ul comenzii
* observations = observatii

# Raspuns
Un obiect cu urmatoarele atribute
* success = 1 -> operatiunea a fost executata cu succes

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examhttps://github.com/celdotro/marketplaceples/blob/master/Orders/16.addOrderObservations.php](https://github.com/celdotro/marketplace_examples/blob/master/Orders/16.addOrderObservations.php)

# Exemplu - JSON
```JSON
{
  "request": {
   "orders_id": 1,
   "observations": "X" 
  },
  
  "response": {
    "success": 1
  }
}
```