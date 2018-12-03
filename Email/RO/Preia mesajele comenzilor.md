# Despre
* Preia mesajele comenzilor

# Clasa
celmarket\Email\EmailOrder

# Metoda
getOrdersContacts

# API
* metoda: email
* actiune: getOrdersContacts

# Parametri
* minDate = data minima
* maxDate = data maxima
* email = adresa de e-mail a clientului
* name = numele clientului
* site = site-ul de pe care a fost data comanda
* raspuns = daca a fost trimis un raspuns
  * -1 = nu filtra
  * 0 = nu a fost trimis raspuns
  * 1 = a fost trimis raspuns

# Raspuns
Un obiect cu urmatoarele atribute
* contacts = mesajele -> array
  * (element din array) = mesaj
    * id = ID-ul mesajului
    * id_identificare = ID-ul comenzii / numarul facturii
    * tip_identificare = identificat prin comanda / factura
    * customers_id = ID-ul clientului
    * nume_client = numele clientului
    * email_client = email-ul clientului
    * telefon_client = telefonul clientului
    * mesaj = intrebarea
    * rezolvat = daca a fost rezolvat
    * actualizat = daca a fost actualizat
    * sursa_site = site-ul sursa
    * data = data mesajului
    * orders_id = ID-ul comenzii
    * hasAnswer = are raspuns
* sites = site-uri -> array
  * (element din array) = site

# Exemplu - PHP

# Exemplu - JSON
```JSON
{
  "request": {
    "minDate": "X",
    "maxDate": "X",
    "email": "X",
    "name": "X",
    "site": "X",
    "raspuns": -1
  },
  
  "response": {
    "contacts": [
      {
        "id": 1,
        "id_identificare": 1,
        "tip_identificare": 1,
        "customers_id": 1,
        "nume_client": "X",
        "email_client": "X",
        "telefon_client": "X",
        "mesaj": "X",
        "rezolvat": 0,
        "actualizat": 0,
        "sursa_site": "X",
        "data": "X",
        "orders_id": 1,
        "hasAnswer": 1
      }
    ]
  }
}
```