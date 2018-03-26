# Despre
* Trimite o notificare prin care se doreste eliminarea facturii

# Clasa
celmarket\Email\EmailOrder

# Metoda
notifyInvoiceRemoval

# Parametri
* orders_id = ID-ul comenzii
* reason = motivul eliminarii

# Raspuns
Un obiect cu urmatoarele atribute
* success = 1 => operatiunea a fost executata cu succes

# Exemplu
> [https://github.com/celdotro/marketplace_examples/blob/master/Email/14.notifyInvoiceRemoval.php](https://github.com/celdotro/marketplace_examples/blob/master/Email/14.notifyInvoiceRemoval.php)