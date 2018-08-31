# Despre
* Exporta lista de produse in format xlsx

# Clasa
celmarket\Products\ProductsList

# Metoda
exportProducts

# API
* metoda: products
* actiune: exportProducts
 
# Parametri
(niciun parametru)

# Raspuns
Un obiect cu urmatoarele atribute
* file = fisierul xlsx encodat in base64 impreuna cu mime type

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Products/15.exportProducts.php](https://github.com/celdotro/marketplace_examples/blob/master/Products/15.exportProducts.php)

# Exemplu - JSON
```JSON
{
  "request": {
    
  },
  
  "response": {
   "file": "X" 
  }
}
```