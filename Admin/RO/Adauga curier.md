# Despre
* Trimite email pentru adaugarea unui nou curier

# Clasa
celmarket\Admin\AdminAddress

# Metoda
addCourier

# API
* metoda: admininfo
* actiune: addCourier
 
# Parametri
* name = numele curierului

# Raspuns
Un obiect cu urmatoarele atribute
* success = 1 - operatiunea a fost executata cu succes

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/18.addCourier.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/18.addCourier.php)

# Exemplu - JSON
```JSON
{
  "request": {
    "name": "X"
  },
  
  "response": {
    "success": 1
  }
}
```