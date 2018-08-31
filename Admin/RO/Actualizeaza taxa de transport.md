# Despre
Actualizeaza o taxa de transport

# Clasa
celmarket\Admin\AdminInformation

# Metoda
updateTransportTax

# API
* metoda: admininfo
* actiune: updateTransportTax
 
# Parametri
* id = ID-ul categoriei
* newValue = noua valoare a taxei
* impusa = taxa este impusa indiferent de cantitate

# Raspuns
Un obiect cu urmatoarele atribute
* success = 1 - operatiunea a fost executata cu succes

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/14.updateTransportTax.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/14.updateTransportTax.php)

# Exemplu - JSON
```JSON
{
  "request": {
   "id": 1,
   "newValue": 1,
   "impusa": 1 
  },
  
  "response": {
    "success": 1
  }
}
```