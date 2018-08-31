# Despre
Factureaza produsele disponibile
* **Atentie**: Daca se incearca facturarea mai multor produse decat disponibile pentru facturare, se va anula intreaga factura
* **Atentie**: Reducerile vor fi facturate integral

# Clasa
celmarket\Admin\AdminReports

# Metoda
billProducts

# API
* metoda: admininfo
* actiune: billProducts
 
# Parametri
* (array) = produsele de facturat
  * (element din array) = produs
    * products_model = modelul produsului
    * pv = pretul de vanzare
    * pi = pretul de intrare
    * cantitate = cantitatea de facturat
    * sr = seria facturii
    * nr = numarul facturii

# Raspuns
Un obiect cu urmatoarele atribute
* success = 1 - operatia a fost executata cu succes

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/11.billProducts.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/11.billProducts.php)

# Exemplu - JSON
```JSON
{
  "request": {
    "0" : {
      "products_model": "X",
      "pv": 0,
      "pi": 0,
      "cantitate": 1,
      "sr": "X",
      "nr": 1
    }
  },
  
  "response": {
    "success": 1
  }
}
```