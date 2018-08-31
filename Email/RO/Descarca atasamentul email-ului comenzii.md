# Despre
* Descarca un atasament aferent email-ului unei comenzi si informatii relevante despre acesta

# Clasa
celmarket\Email\EmailOrder;

# Metoda
downloadOrderEmailAttachment

# API
* metoda: email
* actiune: downloadOrderEmailAttachment
 
# Parametri
* emailID = ID-ul email-ului
* attachmentNumber = numarul atasamentului

# Raspuns
Un obiect cu urmatoarele atribute
* type = tipul atasamentului
* filename = numele fisierului atasat
* attachment = continutul atasamentului encodat in base64
* mime = tipul mime al fisierului

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Email/19.downloadOrderEmailAttachment.php](https://github.com/celdotro/marketplace_examples/blob/master/Email/19.downloadOrderEmailAttachment.php)

# Exemplu - JSON
```JSON
{
  "request": {
   "emailID": 1,
   "attachmentNumber": 1 
  },
  
  "response": {
    "type": "X",
    "filename": "X",
    "attachment": "X",
    "mime": "X"
  }
}
```