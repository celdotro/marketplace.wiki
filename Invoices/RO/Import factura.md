# Despre
* Permite importul unei facturi
* Daca exista produse fara stoc, factura nu va putea fi importata

# Clasa
celmarket\Invoices\InvoicesData - deprecated

celmarket\Orders\OrdersUpdate
# Metoda
importInvoice

# API
* metoda: orders
* actiunea: importInvoice
 
# Parametri
* orders_id = id-ul comenzii
* serie = seria facturii
* nr = numarul facturii

# Raspuns
Un obiect cu urmatoarele atribute
* status = 1 - operatiunea a fost executata cu succes

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Orders/16.importInvoice.php](https://github.com/celdotro/marketplace_examples/blob/master/Orders/16.importInvoice.php)

# Exemplu - JSON
```JSON
{
  "request": {
   "orders_id": 1,
   "serie": "X",
   "nr": 1 
  },
  
  "response": {
    "status": 1
  }
}
```