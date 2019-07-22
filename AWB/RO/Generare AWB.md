# Despre
* Generare AWB

# Clasa
celmarket\AWB\AWBImport

# Metoda
generateAwb

# API
* metoda: orders
* actiune: generateAwb

# Parametri
* orders_id = ID-ul comenzii
* idAddress = ID-ul adresei

# Raspuns
Un obiect cu urmatoarele atribute
*  awb = numarul noului AWB

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/AWB/5.generateAwb.php](https://github.com/celdotro/marketplace_examples/blob/master/AWB/5.generateAwb.php)

# Exemplu - JSON
```JSON
{
  "request": {
    "orders_id": 123,
    "idAddress": 123
  },
  
  "response": {
    "awb": 123
  }
}
```