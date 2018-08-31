# Despre
* Preia intrebarile despre o comanda

# Clasa
celmarket\Email\EmailCommunication

# Metoda
getOrderContact

# API
* metoda: email
* actiune: getOrderContact
 
# Parametri
* orders_id = ID-ul comenzii

# Raspuns
Un obiect cu urmatoarele atribute
* (atribut) = fir de discutie pentru o intrebare -> array
  * (element din array) = intrebare/raspuns
      * pentru type = 0 - intrebare
          * id = id-ul raspunsului
          * client = numele clientului
          * message = mesajul clientului
          * date = data mesajului
          * type = tipul mesajului
       * pentru type = 1
          * message = mesajul afiliatului
          * data = data mesajului
          * type = tipul mesajului

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Email/17.getOrderContact.php](https://github.com/celdotro/marketplace_examples/blob/master/Email/17.getOrderContact.php)

# Exemplu - JSON
```JSON
{
  "request": {
   "orders_id": 1 
  },
  
  "response": {
    "0": {
      "id": 1,
      "client": "X",
      "message": "X",
      "date": "01-01-2018",
      "type": 0
    }
  }
}
```