# Despre
* Atribuie un cod MCC contului curent

# Clasa
celmarket\Admin\AdminInformation

# Metoda
addMccCode

# API
* metoda: admininfo
* actiune: addMccCode
 
# Parametri
* mcc = MCC

# Raspuns
Un obiect cu urmatoarele atribute
* success = 1 -> operatiunea a fost executata cu succes

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/27.addMccCode.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/27.addMccCode.php)

# Exemplu - JSON
```JSON
{
  "request": {
   "mcc": "X",
  },
  
  "response": {
    "message": "MCC-ul exista"
  }
}
```