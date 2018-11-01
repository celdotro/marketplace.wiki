# Despre
* Permite actualizarea greutatii comenzii

# Clasa
celmarket\Orders\OrdersUpdate

# Metoda
addWeightToOrder

# API
* metoda: orders
* actiune: addWeightToOrder

# Parametri
* orders_id = ID-ul comenzii
* weight = greutatea

# Raspuns
Un obiect cu urmatoarele atribute
* success = 1 -> operatiunea a fost executata cu succes

# Exemplu - PHP

# Exemplu - JSON
```JSON
{
  "request": {
    "orders_id"": 1,
    "weight": -1
  },
  
  "response": {
    "success": 1
  }
}
```