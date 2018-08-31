# Despre
Trimite un raspuns catre email-ul unui client referitor la un anumit produs

# Clasa
EmailCommunication

# Metoda
answerProductEmail

# Parametri
* questionID = ID-ul intrebarii
* answer = raspunsul

# API
* metoda: email
* actiune: answerProductEmail
 
# Raspuns
Un obiect cu urmatoarele atribute
* success = 1 - operatiunea a fost executata cu succes

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Email/7.answerProductEmail.php](https://github.com/celdotro/marketplace_examples/blob/master/Email/7.answerProductEmail.php)

# Exemplu - JSON
```JSON
{
  "request": {
   "questionID": 1,
   "answer": "X" 
  },
  
  "response": {
    "success": 1
  }
}
```