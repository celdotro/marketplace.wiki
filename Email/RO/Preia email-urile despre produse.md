# Despre
Preia email-urile fara raspuns despre produse

# Clasa
EmailCommunication

# Metoda
getProductEmails

# API
* metoda: email
* actiune: getProductEmails
 
# Parametri
(optional) product_model = modelul produsului cautat

# Raspuns
Un obiect cu urmatoarele atribute
* array = intrebarile gasite
  * id = ID-ul intrebarii
  * nume = numele clientului
  * intrebare = continutul intrebarii
  * data = data intrebarii

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Email/6.getProductEmails.php](https://github.com/celdotro/marketplace_examples/blob/master/Email/6.getProductEmails.php)

# Exemplu - JSON
```JSON
{
  "request": {
    "product_model": "X"
  },
  
  "response": {
    "0": {
      "id": 1,
      "nume": "X",
      "intrebare": "X",
      "data": "01-01-2018"
    }
  }
}
```