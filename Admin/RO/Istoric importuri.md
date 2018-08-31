# Despre
* Returneaza date despre istoricul importurilor

# Clasa
celmarket\Admin\AdminHistory

# Metoda
getImportHistory

# API
* metoda: admininfo
* actiune: getImportHistory
 
# Parametri
(toti parametrii sunt optionali)
* date_start = data de inceput
* date_stop = data de sfarsit
* import_type = tipul importului
* page = numarul paginii (implicit 0)

# Raspuns
Un obiect cu urmatoarele atribute
* imports = array care contine istoricul importurilor 
    * (element din array) = date despre un import
      * id = ID-ul importului
      * data_import = data importului
      * tip_import = tipul importului
      * fisier = fisierul importat
      * status = statusul importului
      * rezultate_import = rezultatele importului
* total = numarul total de importuri

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/3.getImportHistory.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/3.getImportHistory.php)

# Exemplu - JSON
```JSON
{
  "request": {
    "date_start": "01-01-2018",
    "date_stop": "01-01-2018",
    "import_type": 1,
    "page": 0
  },
  
  "response": {
    "imports": [
      "id": 1,
      "data_import": "01-01-2018",
      "tip_import": 1,
      "fisier": "x",
      "status": 1,
      "rezultate_import": "x"
    ],
    "total": 1
  }
}
```