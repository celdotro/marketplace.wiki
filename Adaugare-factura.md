# Despre
* Permite atasarea unei facturii la comanda

# Clasa
celmarket\Invoices\InvoicesData

# Metoda
addOrderInvoice

# API
* metoda: orders
* actiunea: addOrderInvoice
 
# Parametri
* oid = id-ul comenzii (obligatoriu)
* series = seria facturii (obligatoriu pentru providerId = 0)
* number = numarul facturii (obligatoriu pentru providerId = 0)
* file = factura in format binar (obligatoriu pentru providerId = 0)
* providerId = ID-ul serviciului de facturare (optional, implicit = 0)


# Raspuns
Un obiect cu urmatoarele atribute
* series = Seria facturii
* number = Numarul facturii

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Invoices/2.removeInvoice.php](https://github.com/celdotro/marketplace_examples/blob/master/Invoices/2.removeInvoice.php)
# Documentatie Postman
> [https://documenter.getpostman.com/view/7949575/UzBiQ8zj#29f791ae-bc11-4142-9c18-c6e567e8f850](https://documenter.getpostman.com/view/7949575/UzBiQ8zj#29f791ae-bc11-4142-9c18-c6e567e8f850)