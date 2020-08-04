# Despre
* Listeaza curierii

# Clasa
celmarket\Admin\AdminCouriers

# Metoda
getCouriers

# API
* metoda: admininfo
* actiune: getCouriers
 
# Parametri
(Niciun parametru)

# Raspuns
Un array cu urmatoarele elemente
* (element din  array) = un curier -> obiect
    * id = ID-ul curierului
    * uid = identificator curier
    * name = nume curier
    * awb_formats = lista cu formatele awb acceptate
    * services = lista cu serviciile acceptate
    * epod = accepta ePOD
        * 1 = accepta ePOD
        * 0 = nu accepta ePOD
    * status = status curier
        * 1 = curierul este activ
        * 0 = curierul este inactiv

# Exemplu - PHP
<!-- > [https://github.com/celdotro/marketplace_examples/blob/master/Admin/6.listAddresses.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/6.listAddresses.php) -->

# Exemplu - JSON
```JSON
{
    "request": {},

    "response": [
        {
            "id": 1,
            "uid": "fancourier",
            "name": "Fan Courier",
            "awb_formats": ["A4", "A5", "A6"],
            "services": [],
            "epod": 1,
            "status": 1
        },
        {
            "id": 4,
            "uid": "dpd",
            "name": "DPD",
            "awb_formats": ["A4", "A6"],
            "services": [
                {
                    "text": "DPD Standard",
                    "value": 2505
                },
                {
                    "text": "Clasic National",
                    "value": 2002
                },
                {
                    "text": "Clasic National LOCO",
                    "value": 2113
                }
            ],
            "epod": 0,
            "status": 1
        }
    ]
}
```