# Despre
* Raspunde unei cereri de retur

# Clasa
celmarket\Email\EmailCommunication

# Metoda
answerReturnRequest

# API
* metoda: email
* actiune: answerReturnRequest
 
# Parametri
* id = ID-ul cererii la care se ofera raspuns
* answer = raspunsul
* images = imaginile (trebuie deschise cu fopen in modul citire)

# Raspuns
Un obiect cu urmatoarele atribute
* success = 1 -> operatiunea a fost efectuata cu succes

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Email/11.answerReturnRequests.php](https://github.com/celdotro/marketplace_examples/blob/master/Email/11.answerReturnRequests.php)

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