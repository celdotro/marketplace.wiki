# Despre
Preia cererile de service sau retur ale clientilor

# Clasa
AdminReports

# Metoda
getServiceRequests

# Parametri
* type = tipul raportului
  * 0 = service
  * 1 = retur
* page = pagina (grupuri de 50)

# Raspuns
Un array cu urmatoarele campuri
* (element din array) = cerere
  * id_unic = id-ul cererii
  * nr = numarul cererii
  * nume = numele clientului
  * nrfactura = numar factura
  * produsul = denumirea produsului
  * cantitate = cantitatea comandata
  * datal = data cererii
  * motiv = motivul
  * obs = observatii
  * dorinta_client = dorinta clientului

# Exemplu
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/12.getServiceRequests.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/12.getServiceRequests.php)