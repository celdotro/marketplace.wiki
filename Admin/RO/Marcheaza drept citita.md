# Despre
*  Marcheaza o notificare drept citita

# Clasa
celmarket\Admin\AdminAccount

# Metoda
markAsSeen

# API
* metoda: admininfo
* actiune: markAsSeen
 
# Parametri
* id = notification's ID

# Raspuns
Un obiect cu urmatoarele atribute
* success = 1 - operatiunea a fost executata cu succes

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/20.markAsSeen.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/20.markAsSeen.php)

# Exemplu - JSON
```JSON
{
  "request": {
   "id": 1 
  },
  
  "response": {
    "currentServerTime": "2018-01-01 00:00:00"
  }
}
```