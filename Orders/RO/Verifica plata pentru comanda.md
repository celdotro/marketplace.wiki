# Despre
Verifica daca pentru o anumita comanda a fost efectuata plata

# Clasa
celmarket\Orders\OrdersData;

# Metoda
checkPaymentForOrder

# API
* metoda: orders
* actiune: checkPaymentForOrder
 
# Parametri
order_id = numarul comenzii

# Raspuns
Un obiect cu urmatoarele atribute
* hasPaid = arata starea efectuarii platii
  * 1 = a platit integral
  * 0 = nu a platit integral

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Orders/11.checkPaymentForOrder.php](https://github.com/celdotro/marketplace_examples/blob/master/Orders/11.checkPaymentForOrder.php)

# Exemplu - JSON
```JSON
{
  "request": {
   "order_id": 1 
  },
  
  "response": {
    "hasPaid": 0
  }
}
```