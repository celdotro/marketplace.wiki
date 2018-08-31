# Despre
Listeaza produsele facturabile

# Clasa
celmarket\Admin\AdminReports

# Metoda
getBillableProducts

# API
* metoda: admininfo
* actiune: getBillableProducts
 
# Parametri
(niciun parametru)

# Raspuns
Un obiect cu urmatoarele atribute
* (atribut) = produs facturabil -> array
  * products_model = modelul produsului
  * pv = pretul de vanzare (fara TVA)
  * pi = pretul de intrare
  * cantitate = cantitatea de facturat
  * categorie = denumirea categoriei produsului

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/10.getBillableProducts.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/10.getBillableProducts.php)

# Exemplu - JSON
```JSON
{
  "request": {
    
  },
  
  "response": {
    [
      {
        "products_model": "X",
        "pv": 1,
        "pi": 1,
        "cantitate": 1,
        "categorie": 1
      }
    ] 
  }
}
```