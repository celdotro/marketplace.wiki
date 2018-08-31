# Despre
Seteaza o comanda ca fiind gata de livrare

# Clasa
celmarket\Orders\OrdersStatus

# Metoda
setReadyForDelivery

# API
* metoda: orders
* actiune: setReadyForDelivery
 
# Parametri
* cmd = numarul comenzii

# Raspuns
Un obiect cu urmatoarele atribute
* success = 1 - operatiunea a fost executata cu succes

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Orders/15.setReadyForDelivery.php](https://github.com/celdotro/marketplace_examples/blob/master/Orders/15.setReadyForDelivery.php)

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