# Despre
* Preia categoriile cu FAQ

# Clasa
celmarket\Admin\AdminInformation

# Metoda
getCategoriesFaq

# API
* metoda: admininfo
* actiune: getCategoriesFaq
 
# Parametri
(niciun parametru)

# Raspuns
Un obiect cu urmatoarele atribute
* categorii = categoriile gasite -> array
  * (element din array) = categorie
    * id = id-ul categoriei
    * name = denumirea FAQ-ului categoriei
    * cate

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/24.getCategoriesFaq.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/24.getCategoriesFaq.php)

# Exemplu - JSON
```JSON
{
  "request": {
    
  },
  
  "response": {
   "id": 1,
   "name": "X",
   "cate": "X" 
  }
}
```