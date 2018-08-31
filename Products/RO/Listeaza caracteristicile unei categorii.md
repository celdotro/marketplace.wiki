# Despre
* Listeaza caracteristicile unei categorii

# Clasa
celmarket\Products\ProductsList

# Metoda
getCategoryCharacteristics

# API
* metoda: products
* actiune: getCategoryCharacteristics
 
# Parametri
* categ_id = numarul categoriei

# Raspuns
Un obiect cu urmatoarele atribute
* (element din array) = datele unei caracteristici
  * charact_id = id-ul caracteristicii
  * charact_name = numele caracteristicii
  * priority = prioritatea caracteristicii
  * charact_value = valorile acceptate ale caracteristicii -> array daca exista, null daca este permisa orice valoare
    * (element din array) = valoare permisa

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Products/8.getCategoryCharacteristics.php](https://github.com/celdotro/marketplace_examples/blob/master/Products/8.getCategoryCharacteristics.php)

# Exemplu - JSON
```JSON
{
  "request": {
   "categ_id": 1 
  },
  
  "response": {
    "0": {
      "charact_id": 1,
      "charact_name": "X",
      "priority": 1,
      "charact_value": [
        "X"
      ]
    }
  }
}
```