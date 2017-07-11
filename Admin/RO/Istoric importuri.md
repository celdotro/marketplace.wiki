# Despre
* Returneaza date despre istoricul importurilor

# Clasa
celmarket\Admin\History

# Metoda
getImportHistory

# Parametri
(campurile scrise cu caractere aldine sunt obligatorii)
* **date_start** = data de inceput
* **date_stop** = data de sfarsit
* import_type = tipul importului
* page = numarul paginii (implicit 0)

# Raspuns
Un obiect cu urmatoarele atribute
* (element din array) = date despre un import
  * data_import = data importului
  * tip_import = tipul importului
  * fisier = fisierul importat
  * status = statusul importului
  * rezultate_import = rezultatele importului
* total = numarul total de importuri

# Exemplu
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/3.getImportHistory.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/3.getImportHistory.php)