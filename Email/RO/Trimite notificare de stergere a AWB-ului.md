# Despre
* Trimite notificare de stergere a AWB-ului

# Clasa
celmarket\Email\EmailOrder

# Metoda
notifyAWBRemoval

# API
* metoda: email
* actiune: notifyAWBRemoval
 
# Parametri
* orders_id = ID-ul comenzii
* reason = motivul stergerii

# Raspuns
Un obiect cu urmatoarele atribute
* success = 1 -> operatiunea a fost finalizata cu succes

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Email/16.notifyAWBRemoval.php](https://github.com/celdotro/marketplace_examples/blob/master/Email/16.notifyAWBRemoval.php)

# Exemplu - JSON
```JSON
{
  "request": {
   "orders_id": 1,
   "reason": "X" 
  },
  
  "response": {
    "success": 1
  }
}
```