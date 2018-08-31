# Despre
* Actualizeaza adresa unui punct de ridicare pentru curieri
* Adresa va fi procesata prin intermediul API-ului de la Google Maps. Pentru a obtine rezultate relevante, va trebui sa introduceti cat mai multe detalii despre adresa.
* Daca exista comenzi nelivrate la adresa, atunci aceasta nu va fi modificata

# Clasa
celmarket\Admin\AdminAddress

# Metoda
editAddress

# API
* metoda: admininfo
* actiune: editAddress
 
# Parametri
* id = ID-ul adresei ce va fi editata
* address = noua adresa
* courier = ID-ul noului curier

# Raspuns
Un obiect cu urmatoarele atribute
* address = adresa obtinuta prin intermediul API-ului de la Google Maps

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/5.editAddress.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/5.editAddress.php)

# Exemplu - JSON
```JSON
{
  "request": {
    "id": 1,
    "address": "x",
    "courier": 0
  },
  
  "response": {
    "address": "x"
  }
}
```