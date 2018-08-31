# Despre
Actualizeaza in grup toate taxele de transport pentru categoriile disponibile

# Clasa
celmarket\Admin\AdminInformation

# Metoda
insertTaxForAllCategories

# API
* metoda: admininfo
* actiune: insertTaxForAllCategories
 
# Parametri
* newValue = noua valoare a taxei de transport pentru toate categoriile disponibile
* newLimit = noua valoare a limitei pentru toate categoriile

# Raspuns
Un obiect cu urmatoarele atribute
* success = 1 - operatiunea a fost executata cu succes

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/14.updateTransportTax.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/14.updateTransportTax.php)

# Exemplu - JSON
```JSON
{
  "request": {
   "newValue": 1,
   "newLimit": 1 
  },
  
  "response": {
    "success": 1
  }
}
```