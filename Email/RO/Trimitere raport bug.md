# Despre
Trimite mail continand raportul unui bug intalnit in sistem

# Clasa
celmarket\Email\EmailContact

# Metoda
sendBugReport

# API
* metoda: email
* actiune: sendBugReport
 
# Parametri
* message = mesajul transmis de catre afiliat
* debug = parametrii de debug -> array (structura personalizata)

# Raspuns
Un obiect cu urmatoarele atribute
* success = 1 - operatiunea a fost executata cu succes

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Email/5.sendBugReport.php](https://github.com/celdotro/marketplace_examples/blob/master/Email/5.sendBugReport.php)

# Exemplu - JSON
```JSON
{
  "request": {
    "message": "X",
    "debug": "X"
  },
  
  "response": {
    "success": 1
  }
}
```