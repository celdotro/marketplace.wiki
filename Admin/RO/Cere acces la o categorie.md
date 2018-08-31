# Despre
* Cere acces la o categorie

# Clasa
celmarket\Admin\AdminInformation

# Metoda
requestCategoryAccess

# API
* metoda: admininfo
* actiune: requestCategoryAccess
 
# Parametri
* categ_id = ID-ul categoriei

# Raspuns
Un obiect cu urmatoarele atribute
* success = 1 -> operatiunea a fost executata cu succes

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/32.requestCategoryAccess.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/32.requestCategoryAccess.php)

# Exemplu - JSON
```JSON
{
  "request": {
   "categ_id": 1 
  },
  
  "response": {
    "success": 1
  }
}
```