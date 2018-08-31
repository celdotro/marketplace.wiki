# Despre
Schimba modul de plata al unei comenzi

# Clasa
celmarket\Orders\OrdersUpdate

# Metoda
changeOrderPaymentMethod

# API
* metoda: orders
* actiune: changeOrderPaymentMethod
 
# Parametri
* order = ID-ul comenzii
* paymentMethod = metoda de plata
* paidSum = suma platita

# Raspuns
Un obiect cu urmatoarele atribute
* success = 1 -> operatiunea a fost executata cu succes

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Orders/24.ChangeOrderPaymentMethod.php](https://github.com/celdotro/marketplace_examples/blob/master/Orders/24.ChangeOrderPaymentMethod.php)

# Exemplu - JSON
```JSON
{
  "request": {
   "order": 1,
   "paymentMethod": "X",
   "paidSum": 0 
  },
  
  "response": {
    "success": 1
  }
}
```