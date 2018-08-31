# Despre
* Listeaza statusurile disponibile ale comenzilor

# Clasa
celmarket\Orders\OrdersStatus

# Metoda
listStatuses

# API
* metoda: orders
* actiune: listStatuses
 
# Parametri
* (niciun parametru)

# Raspuns
Un obiect cu urmatoarele atribute
  * (atribut) -> status
    * status = ID-ul statusului
    * status_nume = denumirea statusului
    * frontend_visible = este vizibil si in frontend

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Orders/21.listOrderStatuses.php](https://github.com/celdotro/marketplace_examples/blob/master/Orders/21.listOrderStatuses.php)

# Exemplu - JSON
```JSON
{
  "request": {
    
  },
  
  "response": {
   "1": {
    "status": 1,
    "status_nume": "X",
    "frontend_visible": "X"
   } 
  }
}
```