# Despre
* Schimba statusul unui produs dintr-o comanda

# Clasa
celmarket\Orders\OrdersUpdate

# Metoda
changeOrderProductStatus

# Parametri
* orders_products_id = ID-ul produsului din comanda
* status = noul status
  * valori acceptate: 
    * 0 = neverificat
    * 1 = lipsa stoc
    * 2 = pregatit de livrare

# Raspuns
Un obiect cu urmatoarele atribute
* status = 1 -> operatiunea a fost executata cu succes

# Exemplu
> [https://github.com/celdotro/marketplace_examples/blob/master/Orders/20.changeOrderProductStatus.php](https://github.com/celdotro/marketplace_examples/blob/master/Orders/20.changeOrderProductStatus.php)