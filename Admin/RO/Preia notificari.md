# Despre
* Preia notificarile aferente afiliatului

# Clasa
celmarket\Admin\AdminAccount

# Metoda
getNotifications

# API
* metoda: admininfo
* actiune: getNotifications
 
# Parametri
* (niciun parametru)

# Raspuns
Un obiect cu urmatoarele atribute
* notifications = notificarile afertente (array)
  * (element din array) = notificare
    * id = id-ul notificarii
    * title = titlul notificarii
    * message = mesajul
    * date = data adaugarii
    * seen = 1, daca a fost vazuta, 0 altfel
    * href = link-ul intern
* currentServerTime = timpul curent pe server

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/19.getNotifications.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/19.getNotifications.php)

# Exemplu - JSON
```JSON
{
  "request": {
    
  },
  
  "response": {
    "0": {
      "id": 1,
      "title": "X",
      "message": "X",
      "date": "01-01-2018",
      "seen": 1,
      "href": "X"
    }
  }
}
```