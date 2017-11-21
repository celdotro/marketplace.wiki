# Despre
* Adauga o adresa unui nou punct de ridicare pentru curieri
* Adresa va fi procesata prin intermediul API-ului de la Google Maps. Pentru a obtine rezultate relevante, va trebui sa introduceti cat mai multe detalii despre adresa.

# Clasa
celmarket\Admin\AdminAddress

# Metoda
addAddress

# Parametri
* address = noua adresa
* id_curier = ID-ul curierului (optional)
  * 0 = FAN Courier
  * 1 = NemoExpress

# Raspuns
Un obiect cu urmatoarele atribute
* address = adresa obtinuta prin intermediul API-ului de la Google Maps
* courier = curierul folosit

# Exemplu
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/4.addAddress.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/4.addAddress.php)