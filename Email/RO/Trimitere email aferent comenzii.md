# Despre
Trimite clientului un email predefinit aferent unei comenzi

# Clasa
celmarket\Email\EmailOrder

# Metoda
sendOrderEmail

# Parametri
* cmd = ID-ul comenzii
* idEmail = ID-ul email-ului predefinit

# Raspuns
Un obiect cu urmatoarele atribute
* subject = subiectul email-ului
* body = continutul email-ului

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Email/3.sendOrderEmail.php](https://github.com/celdotro/marketplace_examples/blob/master/Email/3.sendOrderEmail.php)

# Exemplu - JSON
```JSON
{
  "request": {
    "cmd": 1,
    "idEmail": "X"
  },
  
  "response": {
    "subject": "X",
    "body": "X"
  }
}
```