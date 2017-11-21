# Despre
* Actualizeaza adresa unui punct de ridicare pentru curieri
* Adresa va fi procesata prin intermediul API-ului de la Google Maps. Pentru a obtine rezultate relevante, va trebui sa introduceti cat mai multe detalii despre adresa.
* Daca exista comenzi nelivrate la adresa, atunci aceasta nu va fi modificata

# Clasa
celmarket\Admin\AdminAddress

# Metoda
editAddress

# Parametri
* id = ID-ul adresei ce va fi editata
* address = noua adresa
* id_curier = noul ID al curierului

# Raspuns
Un obiect cu urmatoarele atribute
* address = adresa obtinuta prin intermediul API-ului de la Google Maps

# Exemplu
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/5.editAddress.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/5.editAddress.php)