# Despre
* Listeaza caracteristicile obligatorii ale unei categorii

# Clasa
celmarket\Products\ProductsList

# Metoda
listCategoryMandatoryCharacteristics

# API
* metoda: products
* actiune: listCategoryMandatoryCharacteristics
 
# Parametri
* categ_id = numarul categoriei

# Raspuns
Un obiect cu urmatoarele atribute
* (atribut al obiectului) = datele unei caracteristici
  * (nume) = id-ul caracteristicii
  * (valoare) = numele caracteristicii

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Products/11.getCategoryMandatoryCharacteristics.php](https://github.com/celdotro/marketplace_examples/blob/master/Products/11.getCategoryMandatoryCharacteristics.php)

# Exemplu - JSON
```JSON
{
  "request": {
   "categ_id": 1 
  },
  
  "response": {
    "1": "X"
  }
}
```