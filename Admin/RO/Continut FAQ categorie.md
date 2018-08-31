# Despre
* Preia continutul FAQ pentru o categorie

# Clasa
celmarket\Admin\AdminInformation

# Metoda
getCategoryFaqContent

# API
* metoda: admininfo
* actiune: getCategoryFaqContent
 
# Parametri
* category = ID-ul categoriei

# Raspuns
Un obiect cu urmatoarele atribute
* id = ID-ul FAQ-ului
* cat_id = ID-ul categoriei
* title = titlul FAQ-ului
* content = continutul FAQ-ului
* cand = data adaugarii

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/25.getCategoriesFaqContent.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/25.getCategoriesFaqContent.php)

# Exemplu - JSON
```JSON
{
  "request": {
   "category": 1 
  },
  
  "response": {
    "id": 1,
    "cat_id": 1,
    "title": "X",
    "content": "X",
    "cand": "2018-01-01 00:00:00"
  }
}
```