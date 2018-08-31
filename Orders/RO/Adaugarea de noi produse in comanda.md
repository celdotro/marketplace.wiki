# Despre
* Adauga noi produse intr-o comanda existenta

# Clasa
celmarket\Orders\OrdersUpdate

# Metoda
addProductsToOrder

# API
* metoda: orders
* actiune:  addProductsToOrder
 
# Parametri
* order = ID-ul comenzii
* arrProducts = array cu modelele produselor ce se doresc a fi adaugate -> array
  * (element din array) = modelul unui produs ce se doreste a fi adaugat

# Raspuns
Un obiect cu urmatoarele atribute
* success = adaugarea a fost efectuata cu success
  * 1 produs a fost adaugat = adaugarea unui produs a fost efectuata cu succes
  * X produse au fost adaugate = adaugarea a X produse a fost efectuata cu success

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Orders/7.addProductsToOrder.php](https://github.com/celdotro/marketplace_examples/blob/master/Orders/7.addProductsToOrder.php)

# Exemplu - JSON
```JSON
{
  "request": {
   "order": 1,
   "arrProducts": [
    "X"
   ]
  },
  
  "response": {
    "success": 1
  }
}
```