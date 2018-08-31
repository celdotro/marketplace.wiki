# Despre
* Listeaza statusurile ce pot fi folosite pentru anularea unei comenzi

# Clasa
celmarket\Orders\OrdersStatus

# Metoda
listCancellingStatuses

# API
* metoda: orders
* actiune: listCancellingStatuses
 
# Parametri
(niciun parametru)

# Raspuns
Un obiect cu urmatoarele atribute
* lista statusurilor -> array
  * (element din array) = status de anulare
    * id = ID-ul statusului
    * value = valoarea statusului

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Orders/10.listCancellingReasons.php](https://github.com/celdotro/marketplace_examples/blob/master/Orders/10.listCancellingReasons.php)

# Exemplu - JSON
```JSON
{
  "request": {
    
  },
  
  "response": {
    "1": {
      "id": 1,
      "value": "X"
    }
  }
}
```