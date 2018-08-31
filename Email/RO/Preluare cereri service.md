# Despre
* Preia cererile de service aferente afiliatului

# Clasa
celmarket\Email\EmailCommunication

# Metoda
getServiceRequests

# API
* metoda: email
* actiune: getServiceRequests
 
# Parametri
* minDate = data minima
* maxDate = data maxima
* product_model = modelul produsului
* start = pozitia de start

# Raspuns
Un obiect cu urmatoarele atribute
* requests = cererile -> array
  * cerere -> obiect
    * id_unic = ID-ul cererii
    * id_prod_com = ID-ul produsului comandat
    * nume = numele clientului
    * nrfactura = numarul facturii
    * data = data cererii
    * obs = observatiile clientului (mesajul acestuia)
    * products_model = modelul produslui
    * products_name = numele produslui
    * products_url = URL-ul produsului
    * (optional) raspuns = raspunsul afiliatului
* count = numarul de cereri
* start = pozitia de inceput
* limit = numarul de produse listat
* step = numarul de produse pe pagina

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Email/8.getServiceRequests.php](https://github.com/celdotro/marketplace_examples/blob/master/Email/8.getServiceRequests.php)

# Exemplu - JSON
```JSON
{
  "request": {
    "minDate": "01-01-2018",
    "maxDate": "01-01-2018",
    "product_model": "X",
    "start": 1
  },
  
  "response": {
    "requests": [
      {
        "id_unic": 1,
        "id_prod_com": 1,
        "nume": "X",
        "nrfactura": 1,
        "data": "01-01-2018",
        "obs": "X",
        "products_model": "X",
        "products_name": "X",
        "products_url": "X",
        "raspuns": "X"
      }
    ],
    "count": 1,
    "start": 0,
    "limit": 1,
    "step": 1
  }
}
```