# Despre
* Sterge o pagina

# Clasa
celmarket\Pages\PagesDelete

# Metoda
deletePage

# API
* metoda: settings
* actiune: deletePage
 
# Parametri
* id = id-ul paginii

# Raspuns
Un obiect cu urmatoarele atribute
* message = in caz de succes, va contine urmatorul text: "Pagina a fost stearsa";

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Pages/3.deletePages.php](https://github.com/celdotro/marketplace_examples/blob/master/Pages/3.deletePages.php)

# Exemplu - JSON
```JSON
{
  "request": {
   "id": 1 
  },
  
  "response": {
    "message": "X"
  }
}
```