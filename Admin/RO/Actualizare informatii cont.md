# Despre
Actualizeaza urmatoarele date aferente afiliatului: CIF, IBAN, numar de telefon si parola

# Clasa
celmarket\Admin\AdminAccount

# Metoda
updateAccountInformation

# Parametri
(este obligatoriu sa introduceti cel putin 1 parametru)
* cif = codul de identificare fiscala / codul unuic de inregistrare
* iban = Numarul de Cont Bancar International (IBAN)
* telephone = numarul de telefon
* parola = parola afiliatului

# Raspuns
Un obiect cu urmatoarele atribute
* success = 1 => operatiunea a fost executata cu succes

# Exemplu
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/8.updateAccountInformation.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/8.updateAccountInformation.php)