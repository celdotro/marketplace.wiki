# Despre
* Preia notificarile aferente afiliatului

# Clasa
celmarket\Admin\AdminAccount

# Metoda
getNotifications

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

# Exemplu
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/19.getNotifications.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/19.getNotifications.php)