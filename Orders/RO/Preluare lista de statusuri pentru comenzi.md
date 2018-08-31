# Despre
Preluare lista de statusuri ale comenzilor

# Clasa
celmarket\Orders\OrdersStatus

# Metoda
getOrderStatusList

# API
* metoda: orders
* actiune: getOrderStatusList
 
# Parametri
* (niciun parametru)

# Raspuns
Un obiect cu urmatoarele atribute
* (atribut) = status
  * (cheie) = ID status
  * (valoare) = denumire status

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Orders/13.getOrderStatusList.php](https://github.com/celdotro/marketplace_examples/blob/master/Orders/13.getOrderStatusList.php)

# Exemplu - JSON
```JSON
{
  "request": {
    
  },
  
  "response": {
   "1": "X"
  }
}
```