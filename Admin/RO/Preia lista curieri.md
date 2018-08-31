# Despre
* Preia lista curierilor

# Clasa
celmarket\Admin\AdminAccount

# Metoda
getCouriers

# API
* metoda: admininfo
* actiune: getCouriers
 
# Parametri
* (niciun parametru)

# Raspuns
Un obiect cu urmatoarele atribute
* (curier) -> obiect
  * id = id-ul curierului
  * label = numele curierului

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/23.getCouriersList.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/23.getCouriersList.php)

# Exemplu - JSON
```JSON
{
  "request": {
    
  },
  
  "response": {
   "0": {
    "id": 1,
    "label": "X"
   } 
  }
}
```