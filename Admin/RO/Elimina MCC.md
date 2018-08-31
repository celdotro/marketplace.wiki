# Despre
* Elimina un MCC atribuit contului curent

# Clasa
celmarket\Admin\AdminInformation

# Metoda
removeMccCode

# Parametri
* mcc = MCC

# API
* metoda: admininfo
* actiune: removeMccCode
 
# Raspuns
Un obiect cu urmatoarele atribute
* success = 1 -> operatiunea a fost executata cu succes

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/29.removeMccCode.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/29.removeMccCode.php)

# Exemplu - JSON
```JSON
{
  "request": {
   "mcc": "X" 
  },
  
  "response": {
    "success": 1
  }
}
```