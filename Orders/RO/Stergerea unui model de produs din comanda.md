# Despre
* Sterge un produs dintr-o comanda existenta

# Clasa
celmarket\Orders\OrdersUpdate

# Metoda
removeProductsFromOrder

# API
* metoda: orders
* actiune: removeProductsFromOrder
 
# Parametri
* order = ID-ul comenzii
* arrProducts = array cu modelele produselor ce se doresc a fi sterse -> array
  * (element din array) = modelul unui produs ce se doreste a fi sters

# Raspuns
Un obiect cu urmatoarele atribute
* success = stergerea a fost efectuata cu success
  * 1 produs a fost sters = stergerea unui produs a fost efectuata cu succes
  * X produse au fost sters = stergerea a X produse a fost efectuata cu success

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Orders/8.removeProductsFromOrder.php](https://github.com/celdotro/marketplace_examples/blob/master/Orders/8.removeProductsFromOrder.php)

# Exemplu - JSON
```JSON
{
  "request": {
   "order": 1,
   "arrProducts":[
    "X"
   ] 
  },
  
  "response": {
    "success": 1
  }
}
```