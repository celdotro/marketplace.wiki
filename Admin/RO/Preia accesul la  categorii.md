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
* categories = categorii
    * id = id-ul categoriei
    * access = daca are sau nu acces
    * name = denumirea categoriei
    * children = subcategorii
* access = categoriile la care exista deja acces

# Exemplu
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/31.getCategoriesAccess.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/31.getCategoriesAccess.php)