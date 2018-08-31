# Despre
* Anuleaza o anumita comanda
* Este nevoie de un motiv valid
* O comanda nu poate fi anulata daca a fost emisa o factura

# Clasa
celmarket\Orders\OrdersStatus

# Metoda
cancelOrder

# API
* metoda: orders
* actiune: cancelOrder 
 
# Parametri
* order = id-ul comenzii
* reason = motivul stergerii
  * trebuie sa contina cel putin 1 caracter diferit de spatiu

# Raspuns
Un obiect cu urmatoarele atribute
* success = 1 -> stergerea a fost efectuata cu succes

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Orders/5.cancelOrder.php](https://github.com/celdotro/marketplace_examples/blob/master/Orders/5.cancelOrder.php)

# Exemplu - JSON
```JSON
{
  "request": {
   "order": 1,
   "reason": "X" 
  },
  
  "response": {
    "success": 1
  }
}
```