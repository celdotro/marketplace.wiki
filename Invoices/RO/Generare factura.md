# Despre
* Permite generarea unei facturi
* Daca exista produse fara stoc, factura nu va putea fi generata

# Clasa
celmarket\Invoices\InvoicesGenerate

# Metoda
generateInvoice

# Parametri
* order = id-ul comenzii

# Raspuns
Un obiect cu urmatoarele atribute
* nr_factura = numarul facturii

# Exemplu
> [https://github.com/celdotro/marketplace_examples/blob/master/Invoices/1.generateInvoice.php](https://github.com/celdotro/marketplace_examples/blob/master/Invoices/1.generateInvoice.php)