# Despre
Metoda de stergere presupune existenta unui AWB atasat unei anumite comenzi, asadar este nevoie de specificarea ID-ului comenzii.

# Clasa
celmarket\AWB\AWBDelete

# Metoda
deleteAwb

# API
* metoda: orders
* actiune: deleteAwb 
 
# Parametri
* cmd = ID-ul comenzii

# Raspuns
Un obiect cu urmatoarele atribute
* success = 1 -> operatiunea a fost executata cu succes

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/AWB/2.deleteAwb.php](https://github.com/celdotro/marketplace_examples/blob/master/AWB/2.deleteAwb.php)

# Exemplu - JSON
```JSON
{
  "request": {
   "cmd": 1 
  },
  
  "response": {
    "success": 1
  }
}
```