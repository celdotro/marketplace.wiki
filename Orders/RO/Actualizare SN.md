# Despre
Actualizeaza SN-ul unui produs comandat

# Clasa
OrdersData

# Metoda
updatesn

# Parametri
* id_disp_fact = ID-ul dispozitiei de facturare
* products = array cu produsele -> array
  * (element din array) = produs -> array
    * model = modelul produsului
    * sn = SN-ul produsului

# Raspuns
Un obiect cu urmatoarele atribute
* success = 1 -> operatiunea a fost executata cu succes

# Exemplu
> [https://github.com/celdotro/marketplace_examples/blob/master/Orders/13.getOrderStatusList.php](https://github.com/celdotro/marketplace_examples/blob/master/Orders/13.getOrderStatusList.php)