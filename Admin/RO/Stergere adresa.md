# Despre
* Stergerea adresei unui punct de ridicare pentru curieri
* Daca exista comenzi nelivrate la adresa, atunci aceasta nu va fi stearsa

# Clasa
celmarket\Admin\AdminAddress

# Metoda
deleteAddress

# API
* metoda: admininfo
* actiune: deleteAddress
 
# Parametri
* id = ID-ul adresei

# Raspuns
Un obiect cu urmatoarele atribute
* deleted = stergerea a fost efectuata cu succes

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/7.deleteAddress.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/7.deleteAddress.php)

# Exemplu - JSON
```JSON
{
  "request": {
   "id": 1 
  },
  
  "response": {
    "deleted": 1
  }
}
```