# Despre
* Listeaza facturile atasate unei comenzi

# Clasa
celmarket\Invoices\InvoicesData

# Metoda
getOrderInvoices

# API
* metoda: orders
* actiunea: getOrderInvoices
 
# Parametri
* orders_id = id-ul comenzii (obligatoriu)


# Raspuns
Un obiect cu urmatoarele atribute
* id = ID-ul intern al facturii
* series = Seria facturii
* number = Numarul facturii
* providerId = ID-ul serviciului de facturare (0 - Standard, 1 - Smartbill, 2 - FGO, 3 - Oblio, 4 - Facturis)

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Invoices/2.removeInvoice.php](https://github.com/celdotro/marketplace_examples/blob/master/Invoices/2.removeInvoice.php)
# Documentatie Postman
> [https://documenter.getpostman.com/view/7949575/UzBiQ8zj#29f791ae-bc11-4142-9c18-c6e567e8f850](https://documenter.getpostman.com/view/7949575/UzBiQ8zj#29f791ae-bc11-4142-9c18-c6e567e8f850)