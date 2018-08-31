# Despre
* Raspunde unei cereri de service

# Clasa
celmarket\Email\EmailCommunication

# Metoda
answerServiceRequest

# API
* metoda: email
* actiune: answerServiceRequest
 
# Parametri
* id = ID-ul cererii la care se ofera raspuns
* answer = raspunsul
* images = imaginile (trebuie deschise cu fopen in modul citire)

# Raspuns
Un obiect cu urmatoarele atribute
* success = 1 -> operatiunea a fost efectuata cu succes

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Email/9.answerServiceRequests.php](https://github.com/celdotro/marketplace_examples/blob/master/Email/9.answerServiceRequests.php)

# Exemplu - JSON
```JSON
{
  "request": {
   "id": 1,
   "answer": "X",
   "images": "X" 
  },
  
  "response": {
    "success": 1
  }
}
```