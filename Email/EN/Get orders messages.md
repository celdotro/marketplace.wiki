# About
* Retrieves orders messages

# Class
celmarket\Email\EmailOrder

# Method
getOrdersContacts

# API
* method: email
* action: getOrdersContacts

# Parameters
* minDate = minimum date
* maxDate = maximum date
* email = client's email address
* name = client's name
* site = order's site
* raspuns = if an answer was sent
  * -1 = don't filter
  * 0 = no answer was sent
  * 1 = an answer was sent 
  
# Response
An object with the following attributes
* contacts = messages -> array
  * (array element) = message
    * id = message's ID
    * id_identificare = order's ID / invoice's number
    * tip_identificare = identified by order / invoice
    * customers_id = client's ID
    * nume_client = client's name
    * email_client = client's email
    * telefon_client = client's phone
    * mesaj = question
    * rezolvat = if it was solved
    * actualizat = if it was updated
    * sursa_site = source site
    * data = message's date
    * orders_id = order's ID
    * hasAnswer = has answer
* sites = sites -> array
  * (array element) = site

# Example - PHP

# Example - JSON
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