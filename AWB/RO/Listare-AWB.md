# Despre
* Listeaza toate AWB-urile unei comenzi

# Clasa
celmarket\Orders\OrdersAWB

# Metoda
getAwbs

# API
* metoda: orders
* actiune: getOrderAwbs

# Parametri
* orders_id = ID-ul comenzii

# Raspuns
Un obiect cu urmatoarele atribute
* success = 1 sau 0
* list = lista de AWB-uri -> array
    * (element din array) = un AWB -> obiect
        * id = ID-ul AWB-ului
        * courier_account = ID-ul contului de curier
        * courier_id = ID-ul curierului
        * courier = numele curierului
        * awb_number = numarul AWB
        * status_id = ID status AWB
        * added = data adaugarii (Y-m-d H:i:s)

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/AWB/2.getAwbs.php](https://github.com/celdotro/marketplace_examples/blob/master/AWB/2.getAwbs.php)

# Exemplu - JSON
```JSON
{
    "request": {
        "orders_id": 123
    },

    "response": {
        "success": 1,
        "list": [
            {
                "id": "e59b2779414e8a2ab9f9c753cb33ef39",
                "courier_account": 6,
                "courier_id": 1,
                "courier": "Fan Courier",
                "awb_number": "2225000120072",
                "status_id": 1,
                "added": "12-08-2020 11:09"
            }
        ]
    }
}
```