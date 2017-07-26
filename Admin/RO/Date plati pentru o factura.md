# Despre
Returneaza date despre platile efectuate de Corsar Online catre afiliat pentru o anumita factura si comanda

# Clasa
celmarket\Admin\AdminPayments

# Metoda
showPayments

# Parametri
* numInvoice = numarul facturii
* numOrder = numarul comenzii

# Raspuns
Un obiect cu urmatoarele atribute
* payments = platile efectuate -> array
  * (element din array) = plata -> obiect
    * data = data platii
    * suma = suma platita
* invoiceValue = valoarea facturii
* paidAmount = totalul sumelor platite
* unpaidAmount = suma ramasa de plata

# Exemplu
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/2.showPayments.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/2.showPayments.php)