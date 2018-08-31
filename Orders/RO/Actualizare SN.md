# Despre
Actualizeaza SN-ul unui produs comandat

# Clasa
OrdersData

# Metoda
updatesn

# API
* metoda: orders
* actiune:  updatesn
 
# Parametri
* id_disp_fact = ID-ul dispozitiei de facturare
* products = array cu produsele -> array
  * (element din array) = produs -> array
    * model = modelul produsului
    * sn = SN-ul produsului

# Raspuns
Un obiect cu urmatoarele atribute
* success = 1 -> operatiunea a fost executata cu succes

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Orders/13.getOrderStatusList.php](https://github.com/celdotro/marketplace_examples/blob/master/Orders/13.getOrderStatusList.php)

# Exemplu - JSON
```JSON
{
  "request": {
    "id_disp_fact": 1,
    "products": [
      {
        "model": "X",
        "sn": "X"
      }
    ]
  },
  
  "response": {
    "success": 1
  }
}
```