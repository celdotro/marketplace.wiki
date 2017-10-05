# Despre
Listeaza produsele facturabile

# Clasa
celmarket\Admin\AdminReports

# Metoda
getBillableProducts

# Parametri
(niciun parametru)

# Raspuns
Un obiect cu urmatoarele atribute
* (atribut) = produs facturabil -> array
  * products_model = modelul produsului
  * pv = pretul de vanzare (fara TVA)
  * pi = pretul de intrare
  * cantitate = cantitatea de facturat
  * categorie = denumirea categoriei produsului

# Exemplu
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/10.getBillableProducts.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/10.getBillableProducts.php)