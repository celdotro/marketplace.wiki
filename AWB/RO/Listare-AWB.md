# Despre
Listarea unui AWB presupune trimiterea id-ului comenzii metodei din API.  

# Clasa
celmarket\AWB\AWBInfo

# Metoda
printAwb

# API
* metoda: orders
* actiune: printAwb
 
# Parametri
* cmd = ID-ul comenzii

# Raspuns
Document PDF encodat in Base64.

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/AWB/3.printAwb.php](https://github.com/celdotro/marketplace_examples/blob/master/AWB/3.printAwb.php)

# Exemplu - JSON
```JSON
{
  "request": {
   "cmd": 1 
  },
  
  "response": {
    "X"
  }
}
```