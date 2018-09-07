# Despre
* Preia datele produselor dintr-o familie

# Clasa
celmarket\Products\ProductsList

# Metoda
getProductsForFamily

# Parametri
* id = ID-ul familiei

# Raspuns
Un obiect cu urmatoarele atribute
* (atribut) = produs
  * (denumire atribut) = numarul de ordine
  * (valoare atribut) = datele produsului -> obiect
    * products_id = ID-ul produsului
    * products_name = numele produsului
    * url = link-ul produsului
    * products_model = modelul produsului
    * products_image = imaginea produsului

# Exemplu - PHP

# Exemplu - JSON
```JSON
{
  "request": {
    "id" : 1
  },
  
  "response": {
    "0": {
      "products_id": 1,
      "products_name": "X",
      "url": "X",
      "products_model": "X",
      "products_image": "X"
    }
  }
}
```