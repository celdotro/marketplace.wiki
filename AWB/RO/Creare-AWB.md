# Despre
* Seteaza un AWB deja generat pe o comanda

# Clasa
celmarket\Orders\OrdersAWB

# Metoda
setAwb

# API
* metoda: orders
* actiune: generateAwb
 
# Parametri
* orders_id = ID-ul comenzii
* courier_id = ID-ul curierului
* awb_number = numarul AWB

# Raspuns
Un obiect cu urmatoarele atribute
* success = 1 sau 0
* awb_number = numarul AWB

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/AWB/1.importAWB.php](https://github.com/celdotro/marketplace_examples/blob/master/AWB/1.importAWB.php)

# Exemplu - JSON
```JSON
{
    "request": {
        "manual": true,
        "orders_id": 1,
        "courier_id": 1,
        "awb_number": "123456789"
    },
  
    "response": {
        "success": 1,
        "awb_number": "123456789"
    }
}
```