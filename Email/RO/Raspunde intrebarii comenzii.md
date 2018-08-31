# Despre
* Trimite raspuns unei intrebari aferenta comenzii

# Clasa
celmarket\Email\EmailCommunication

# Metoda
answerOrderContact

# API
* metoda: email
* actiune: answerOrderContact
 
# Parametri
* id = ID-ul intrebarii
* answer = raspuns

# Raspuns
Un obiect cu urmatoarele atribute
* success = 1 -> actualizarea a fost efectuata cu succes

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Email/18.answerOrderContact.php](https://github.com/celdotro/marketplace_examples/blob/master/Email/18.answerOrderContact.php)

# Exemplu - JSON
```JSON
{
  "request": {
   "id": 1,
   "answer": "X" 
  },
  
  "response": {
    "success": 1
  }
}
```