# Despre
* Schimba statusul unui produs dintr-o comanda

# Clasa
celmarket\Orders\OrdersUpdate

# Metoda
changeOrderProductStatus

# API
* metoda: orders
* actiune: changeOrderProductStatus
 
# Parametri
* orders_products_id = ID-ul produsului din comanda
* status = noul status
  * valori acceptate: 
    * 0 = neverificat
    * 4 = lipsa stoc
    * 5 = pregatit de livrare

# Raspuns
Un obiect cu urmatoarele atribute
* status = 1 -> operatiunea a fost executata cu succes

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Orders/20.changeOrderProductStatus.php](https://github.com/celdotro/marketplace_examples/blob/master/Orders/20.changeOrderProductStatus.php)

# Example - JSON
```JSON
{
  "request": {
   "order_products_id": 1,
   "status": 0 
  },
  
  "response": {
    "status": 1
  }
}
```