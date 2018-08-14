# Despre
* Preia date referitoare la accesul la categorii

# Clasa
celmarket\Admin\AdminInformation

# Metoda
getCategoriesAccess

# Parametri
* (niciun parametru)

# Raspuns
Un obiect cu urmatoarele atribute
* (atribut al obiectului) = categorie
  * daca este frunza
    * id = id-ul categoriei
    * access = daca are sau nu acces
    * name = denumirea categoriei
  * daca nu
    * access = daca are sau nu acces
    * name = denumirea categoriei
    * subcategorii 

# Exemplu
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/31.getCategoriesAccess.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/31.getCategoriesAccess.php)