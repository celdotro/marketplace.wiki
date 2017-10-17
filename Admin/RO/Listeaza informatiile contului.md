# Despre
Preia o lista cu informatii generale ale contului de afiliat

# Clasa
celmarket\Admin\AdminAccount

# Metoda
getAccountInformation

# Parametri
* (niciun parametru)

# Raspuns
Un obiect cu urmatoarele atribute
* IBAN = codul IBAN
* CIF = codul CIF / CUI
* telefon = numarul de telefon
* bank = denumirea bancii (daca banca se afla in lista implicita de banci, atunci ea va fi extrasa automat din IBAN)
* fullName = denumirea completa a firmei (includeti SC, SA, SRL etc.)
* hqAddress = adresa sediului
* description = descrierea firmei
* commission_categories = comisionul fiecarei categorii -> array
  * name = numele categoriei
  * commission = comisionul categoriei
  * children = copiii categoriei -> array

# Exemplu
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/9.getAccountInformation.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/9.getAccountInformation.php)