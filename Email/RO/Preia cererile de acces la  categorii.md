# Despre
* Preia lista ceririlor de acces la categorii

# Clasa
celmarket\Admin\AdminInformation

# Metoda
getRequests

# Parametri
* availability = valabilitate
  * -1 = refuzata
  * 0 = fara raspuns
  * 1 = aprobata
  * 2 = orice status

# Raspuns
Un obiect cu urmatoarele atribute
* requests = lista de cereri
  * category_id = ID-ul categoriei
  * data = data cererii
  * rezolvat = status

# Exemplu
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/33.getCategoryAccessRequests.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/33.getCategoryAccessRequests.php)