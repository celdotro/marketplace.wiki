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

## Lista optiuni **providerId**
0 - Factura standard (parametrul file devine obligatoriu si trebuie sa contina factura in forma binara)  
1 - Factura Smartbill (parametrul file nu mai este luat in considerare. Factura se va emite prin intermediul serviciului Smartbill. Asigurati-va ca aveti configurate datele de conectare pentru Smartbill!)  
2 - Factura FGO (parametrul file nu mai este luat in considerare. Factura se va emite prin intermediul serviciului FGO. Asigurati-va ca aveti configurate datele de conectare pentru FGO!)  
3 - Factura Oblio (parametrul file nu mai este file nu mai este luat in considerare. Factura se va emite prin intermediul serviciului Oblio. Asigurati-va ca aveti configurate datele de conectare pentru Oblio!)  
4 - Factura Facturis (parametrul file nu mai este luat in considerare. Factura se va emite prin intermediul serviciului Facturis. Asigurati-va ca aveti configurate datele de conectare pentru Facturis!)  



# Raspuns
Un obiect cu urmatoarele atribute
* series = Seria facturii
* number = Numarul facturii

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Invoices/2.removeInvoice.php](https://github.com/celdotro/marketplace_examples/blob/master/Invoices/2.removeInvoice.php)
# Documentatie Postman
> [https://documenter.getpostman.com/view/7949575/UzBiQ8zj#29f791ae-bc11-4142-9c18-c6e567e8f850](https://documenter.getpostman.com/view/7949575/UzBiQ8zj#29f791ae-bc11-4142-9c18-c6e567e8f850)