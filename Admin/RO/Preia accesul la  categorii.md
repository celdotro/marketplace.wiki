# Despre
* Preia date referitoare la accesul la categorii

# Clasa
celmarket\Admin\AdminInformation

# Metoda
getCategoriesAccess

# API
* metoda: admininfo
* actiune: getCategoriesAccess
 
# Parametri
* (niciun parametru)

# Raspuns
Un obiect cu urmatoarele atribute
* categories = categorii
    * id = id-ul categoriei
    * access = daca are sau nu acces
    * name = denumirea categoriei
    * children = subcategorii
* access = categoriile la care exista deja acces

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/31.getCategoriesAccess.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/31.getCategoriesAccess.php)

# Exemplu - JSON
```JSON
{
  "request": {
    
  },
  
  "response": {
   "categories": [
    {
      "id": 1,
      "access": 0,
      "name": "X",
      "children": []
    }
   ],
   "access": "X"
  }
}
```