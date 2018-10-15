# Despre
* Preia ID-ul unui producator

# Clasa
celmarket\Products\ProductsList

# Metoda
getManufacturerID

# API
* metoda: products
* actiune: getManufacturerID

# Parametri
* name = numele producatorului

# Raspuns
Un array cu urmatoarele elemente
* (element din array) = producator
  * manufacturers_id = ID-ul producatorului
  * manufacturers_name = numele producatorului

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Products/22.getManufacturerID.php](https://github.com/celdotro/marketplace_examples/blob/master/Products/22.getManufacturerID.php)

# Exemplu - JSON
```JSON
{
  "request": {
    "name": "X"
  },
  
  "response": [
    {
      "manufacturers_id": 1,
      "manufacturers_name": "X"
    }
  ]
}
```