# Despre
* Adauga noi valori in lista unei caracteristici

# Clasa
celmarket\Products\ProductsInsert

# Metoda
addValuesToCharacteristic

# API
* metoda: products
* actiune: addValuesToCharacteristic
 
# Parametri
* categID = ID-ul categoriei
* charactID = ID-ul caracteristicii
* charactValues = valorile caracteristicii -> array
  * (element din array) = o valoare noua a unei caracteristici

# Raspuns
Un obiect cu urmatoarele atribute
* success = 1 -> adaugarea a fost efectuata cu succes
  
# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Products/9.addValuesToCharacteristic.php](https://github.com/celdotro/marketplace_examples/blob/master/Products/9.addValuesToCharacteristic.php)

# Exemplu - JSON
```JSON
{
  "request": {
   "categID": 1,
   "charactID": 1,
   "charactValues": [
    "X"
   ] 
  },
  
  "response": {
    "success": 1
  }
}
```