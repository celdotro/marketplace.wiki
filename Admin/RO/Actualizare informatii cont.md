# Despre
Actualizeaza urmatoarele date aferente afiliatului: CIF, IBAN, numar de telefon, parola, denumirea bancii, denumire completa, adresa sediu si scurta descriere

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
* bank = denumirea bancii (daca banca se afla in lista implicita de banci, atunci ea va fi extrasa automat din IBAN)
* fullName = denumirea completa a firmei (includeti SC, SA, SRL etc.)
* hqAddress = adresa sediului
* description = descrierea firmei
* api_link = api callback
  * link-ul **trebuie** sa aiba 3 parametri:
      1. tip_alerta
      2. valoare_alerta
      3. alti_parametri
    * placeholder-ul de valoare va fi scris sub forma $1$ pentru primul parametru, $2$ pentru al doilea si $3$ pentru al treilea
    * exemplu: **http://exemplu.com/api.php?tip_alerta=$1$&valoare_alerta=$2$&alti_parametri=$3$**

# Raspuns
Un obiect cu urmatoarele atribute
* success = 1 => operatiunea a fost executata cu succes

# Exemplu
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/8.updateAccountInformation.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/8.updateAccountInformation.php)