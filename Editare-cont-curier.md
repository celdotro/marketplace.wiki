# Despre
* Editeaza un cont de curier

# Clasa
celmarket\Admin\AdminCouriers

# Metoda
editAccount

# API
* metoda: admininfo
* actiune: addAccountCourier
 
# Parametri
* id = ID-ul contului de curier
* params = datele contului de curier -> array
    * courier_id = ID-ul curierului
    * name = numele contului de curier
    * awb_format = formatul AWB
    * client_id = ID-ul de client
    * username = nume utilizator cont curier
    * password = parola cont curier
    * service = serviciu curier
    * epod = ePOD
        * 1 = foloseste ePOD
        * 0 = nu foloseste ePOD

# Raspuns
Un obiect cu urmatoarele atribute
* success = TRUE sau FALSE
* error = eroare daca success este FALSE
    * client_id = ID-ul de client nu este valid
    * username = numele de utilizator nu este valid
    * password = parola nu este valida

# Exemplu - PHP
<!-- > [https://github.com/celdotro/marketplace_examples/blob/master/Admin/4.addAddress.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/4.addAddress.php) -->

# Exemplu - JSON
```JSON
{
    "request": {
        "id": 1234,
        "courier_id": 2,
        "name": "Urgent Cargus - TEST",
        "awb_format": "A4",
        "username": "test",
        "password": "123456"
    },
  
    "response": {
        "success": true
    }
}
```