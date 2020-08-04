# Despre
* Listeaza toate conturile de curieri

# Clasa
celmarket\Admin\AdminCouriers

# Metoda
getAccounts

# API
* metoda: admininfo
* actiune: getAccountCouriers
 
# Parametri
(Niciun parametru)

# Raspuns
Un array cu urmatoarele elemente
* (element din array) = un cont curier -> obiect
    * id = ID-ul contului de curier
    * courier_id = ID-ul curierului
    * courier_name = nume curier
    * name = nume cont curier
    * epod = ePOD
        * 1 = foloseste ePOD
        * 0 = nu foloseste ePOD
    * awb_format = format AWB
    * service = serviciu curier
    * default_orders = favorit
        * 1 = cont favorit comenzi
        * 0 = cont nefavorit comenzi
    * status = status cont curier
        * 1 = contul este activ
        * 0 = contul este inactiv

# Exemplu - PHP
<!-- > [https://github.com/celdotro/marketplace_examples/blob/master/Admin/6.listAddresses.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/6.listAddresses.php) -->

# Exemplu - JSON
```JSON
{
    "request": {},

    "response": [
        {
            "id": 123,
            "courier_id": 1,
            "courier_name": "Fan Courier",
            "name": "Fan Courier - TEST",
            "epod": 0,
            "awb_format": "A4",
            "service": "",
            "default_orders": 0,
            "status": 1
        },
        {
            "id": 124,
            "courier_id": 4,
            "courier_name": "DPD",
            "name": "DPD - TEST",
            "epod": 0,
            "awb_format": "A4",
            "service": "2002",
            "default_orders": 1,
            "status": 1
        }
    ]
}
```