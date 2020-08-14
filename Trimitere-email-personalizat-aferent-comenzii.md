# Despre
Trimite clientului un email personalizat aferent unei comenzi

# Clasa
celmarket\Email\EmailOrder

# Metoda
sendOrderCustomEmail

# API
* metoda: email
* actiune: sendOrderCustomEmail
 
# Parametri
(campurile scrise cu caractere aldine sunt obligatorii)
* **cmd** = ID-ul comenzii
* **subject** = subiectul email-ului
* **body** = continutul email-ului
* replyID = ID-ul mesajului la care se raspunde
* attachments = atasamente email
* emailTest = adresa de email pentru teste

# Raspuns
Un obiect cu urmatoarele atribute
* success = 1 => operatiunea a fost efectuata cu succes

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Email/4.sendOrderCustomEmail.php](https://github.com/celdotro/marketplace_examples/blob/master/Email/4.sendOrderCustomEmail.php)

# Exemplu - JSON
```JSON
{
  "request": {
    "cmd": 1,
    "subject": "X",
    "body": "X",
    "replyID": "X"
  },
  
  "response": {
    "success": 1
  }
}
```