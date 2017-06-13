# Despre
* Permite stergerea unei facturi
* O factura nu poate fi stearsa daca exista un AWB pentru comanda pentru care a fost emisa

# Clasa
celmarket\Invoices\InvoicesRemove

# Metoda
removeInvoice

# Parametri
* order = id-ul comenzii

# Raspuns
Un obiect cu urmatoarele atribute
* success = 1 -> stergerea a fost realizata cu succes

# Exemplu
> [https://github.com/celdotro/marketplace_examples/blob/master/Invoices/3.removeInvoice.php](https://github.com/celdotro/marketplace_examples/blob/master/Invoices/3.removeInvoice.php)