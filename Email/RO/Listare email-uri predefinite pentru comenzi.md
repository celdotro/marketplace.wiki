# Despre
Returneaza o lista cu ID-uri si denumirea mesajelor predefinite pentru anumite actiuni legate de comanda

# Clasa
celmarket\Email\EmailOrder

# Metoda
getOrderEmailList

# API
* metoda: email
* actiune: getOrderEmailList
 
# Parametri
(niciun parametru)

# Raspuns
Un obiect cu urmatoarele atribute
* (atribut)
  * (nume atribut) = ID-ul mesajului
  * (valoare atribut) = Denumirea mesajului

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Email/1.getOrderEmailList.php](https://github.com/celdotro/marketplace_examples/blob/master/Email/1.getOrderEmailList.php)

# Exemplu - JSON
```JSON
{
  "request": {
    
  },
  
  "response": {
    "1": "X"
  }
}
```