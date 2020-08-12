# Despre
* Printare AWB

# Clasa
celmarket\Orders\OrdersAWB

# Metoda
printAwb

# API
* metoda: orders
* actiune: downloadAwb

# Parametri
* awb_id = ID-ul AWB-ului

# Raspuns
Un obiect cu urmatoarele atribute
* success = 1 sau 0
* awb_number = numarul AWB
* pdf = document PDF encodat in base64

# Exemplu - PHP
<!-- > [https://github.com/celdotro/marketplace_examples/blob/master/AWB/5.generateAwb.php](https://github.com/celdotro/marketplace_examples/blob/master/AWB/5.generateAwb.php) -->

# Exemplu - JSON
```JSON
{
    "request": {
        "awb_id": "e59b2779414e8a2ab9f9c753cb33ef39"
    },

    "response": {
        "success": 1,
        "awb_number": 123456789,
        "pdf": "JVBERi0xLjQKMSAwIG9i..."
    }
}
```