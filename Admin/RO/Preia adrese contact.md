# Despre
* Preia adresele de contact

# Clasa
celmarket\Admin\AdminAccount

# Metoda
AdminAccount

# API
* metoda: admininfo
* actiune: getContact

# Parametri
* (niciunul)

# Raspuns
Un obiect cu urmatoarele atribute
* contact = adrese de contact -> array
  * (element din array) = adrese de email

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/40.getContact.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/40.getContact.php)

# Exemplu - JSON
```JSON
{
  "request": {
    
  },
  
  "response": {
    "contact": [
      "X"
    ]
  }
}
```