# Despre
* Listeaza statusurile produselor din comanda

# Clasa
celmarket\Orders\OrdersStatus

# Metoda
listProductStatuses

# API
* metoda: orders
* actiune: listProductStatuses
 
# Parametri
* (niciun parametru)

# Raspuns
Un obiect cu urmatoarele atribute
* (atribut) -> status
  * status = ID-ul statusului
  * denumire = denumirea statusului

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
    "denumire": "X"
   } 
  }
}
```