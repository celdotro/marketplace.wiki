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