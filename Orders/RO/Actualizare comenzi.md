# Despre
* Actualizeaza datele unei comenzi
* Daca a fost emisa o factura, singura data care poate fi modificata este statusul livrarii
* Taxele de transport si de deschidere colet vor fi ignorate (nu pot fi modificate)

# Clasa
celmarket\Orders\OrdersUpdate

# Metoda
updateProductsFromOrder

# API
* metoda: orders
* actiune: updateProductsFromOrder 
 
# Parametri
* order = id-ul comenzii
* data = datele produselor ce se doresc a fi modificate -> array
  * (element din array) = produs cu datele aferente -> array
    * products_price = pretul produsului
    * cantitate = cantitatea de produs
    * tva = valoarea procentuala a tva-ului
    * id_prod_com = id-ul de comanda al produsului (id unic indiferent de comanda)
    * deschidere_colet = optiunea de deschidere a coletului
      * 0 = nu se deschide coletul
      * 1 = deschidere colet
    * status_livrare = statusul livrarii
      * 0 = neverificat
      * 4 = lipsa stoc
      * 5 = pregatit de livrare

# Raspuns
Un obiect cu urmatoarele atribute
* numUpdated = numarul produselor actualizate

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Orders/4.updateProductsFromOrder.php](https://github.com/celdotro/marketplace_examples/blob/master/Orders/4.updateProductsFromOrder.php)

# Exemplu - JSON
```JSON
{
  "request": {
    "order": 1,
    "data": [
      {
        "products_price": 1,
        "cantitate": 1,
        "tva": 1,
        "id_prod_com": 1,
        "deschidere_colet": 0,
        "status_livrare": 0
      }
    ]
  },
  
  "response": {
    "numUpdated": 0
  }
}
```