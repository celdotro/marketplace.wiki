# Despre
* Permite generarea unei facturi
* Daca exista produse fara stoc, factura nu va putea fi generata

# Clasa
celmarket\Invoices\InvoicesData

# Metoda
generateInvoice

# Parametri
* orders_id = id-ul comenzii
* serie = seria facturii
* nr = numarul facturii

# Raspuns
Un obiect cu urmatoarele atribute
* success = 1 - operatiunea a fost executata cu succes

# Exemplu
> [https://github.com/celdotro/marketplace_examples/blob/master/Invoices/1.generateInvoice.php](https://github.com/celdotro/marketplace_examples/blob/master/Invoices/1.generateInvoice.php)