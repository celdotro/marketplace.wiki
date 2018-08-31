# Despre
* Se adauga pagini noi sau se actualizeaza pagini vechi

# Clasa
celmarket\Pages\PagesImport

# Metoda
savePage

# API
* metoda: settings
* actiune: savePage
 
# Parametri
* id = id-ul paginii
* data = datele paginii
  * pkey = cheia paginii
  * ctnp = continutul paginii
  * pg_n = numarul paginii

# Raspuns
Un obiect cu urmatoarele atribute
* message = In caz de succes, se va returna un mesaj cu urmatorul text: "Pagina salvata";

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Pages/2.savePages.php](https://github.com/celdotro/marketplace_examples/blob/master/Pages/2.savePages.php)

# Exemplu - JSON
```JSON
{
  "request": {
   "id": 1,
   "data": {
    "pkey": "X",
    "ctnp": "X",
    "pg_n": "X"
   } 
  },
  
  "response": {
    "message": "X"
  }
}
```