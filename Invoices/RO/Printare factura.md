# Despre
* Permite printarea unei facturi

# Clasa
celmarket\Invoices\InvoicesPrint

# Metoda
printInvoice

# Parametri
* order = id-ul comenzii
* skip_check = false -> verifica stocul produselor si printeaza factura numai daca produsele sunt in stoc, true -> printeaza direct factura indiferent de valoarea stocului produselor

# Raspuns
Un document PDF encodat in base64

# Exemplu
> [https://github.com/celdotro/marketplace_examples/blob/master/Invoices/2.printInvoice.php](https://github.com/celdotro/marketplace_examples/blob/master/Invoices/2.printInvoice.php)