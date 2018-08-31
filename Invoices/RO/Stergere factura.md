# Despre
* Permite stergerea unei facturi

# Clasa
celmarket\Invoices\InvoicesData

# Metoda
removeInvoice

# API
* metoda: orders
* actiunea: removeInvoice
 
# Parametri
* orders_id = id-ul comenzii

# Raspuns
Un obiect cu urmatoarele atribute
* success = 1 -> stergerea a fost realizata cu succes

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Invoices/2.removeInvoice.php](https://github.com/celdotro/marketplace_examples/blob/master/Invoices/2.removeInvoice.php)

# Exemplu - JSON
```JSON
{
  "request": {
   "orders_id": 1 
  },
  
  "response": {
    "success": 1
  }
}
```