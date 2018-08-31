# Despre
* Adauga o adresa unui nou punct de ridicare pentru curieri

# Clasa
celmarket\Admin\AdminAddress

# Metoda
addAddress

# API
* metoda: admininfo
* actiune: editAddress
 
# Parametri
* address = noua adresa
* id_curier = ID-ul curierului (optional)
* accData = datele contului de curier

# Raspuns
Un obiect cu urmatoarele atribute
* address = adresa
* courier = curierul folosit

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/4.addAddress.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/4.addAddress.php)

# Exemplu - JSON
```JSON
{
  "request": {
    "address": "x",
    "id_curier": 0,
    "accData": [
      "prop1": "val1",
      "prop2": "val2"
    ]
  },
  
  "response": {
    "address": "x",
    "courier": 0
  }
}
```