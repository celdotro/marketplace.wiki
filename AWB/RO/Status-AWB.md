# Despre
Returneaza statusul unui AWB

# Clasa
celmarket\AWB\AWBInfo

# Metoda
statusAwb

# API
* metoda: orders
* actiune: statusAwb
 
# Parametri
* cmd = numarul comenzii

# Raspuns
Un obiect cu urmatoarele atribute
* id = ID-ul starii
* msg = mesajul returnat

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/AWB/4.statusAwb.php](https://github.com/celdotro/marketplace_examples/blob/master/AWB/4.statusAwb.php)

# Exemplu - JSON
```JSON
{
  "request": {
   "cmd": 1 
  },
  
  "response": {
    "id": 1,
    "msg": "X"
  }
}
```