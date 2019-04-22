# Despre
* Inregistreaza o data personalizata a finalizarii comenzii

# Clasa
celmarket\Orders\OrdersUpdate

# Metoda
changeFinishingDate

# API
* metoda: orders
* actiune: changeFinishingDate

# Parametri
* orders_id = ID-ul comenzii
* date = data finalizarii

# Raspuns
Un obiect cu urmatoarele atribute
* success = 1 -> operatiunea a fost efectuata cu succes

# Exemplu - PHP

# Exemplu - JSON
```JSON
{
  "request": {
    "orders_id" : 1,
    "date" : "X"
  },
  
  "response": {
    "success" : 1
  }
}
````