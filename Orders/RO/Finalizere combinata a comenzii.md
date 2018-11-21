# Despre
Finalizeaza o comanda parcurgand automat toti pasii

# Clasa
celmarket\Orders\OrdersData

# Metoda
finishOrderCombined

# API
* metoda: orders
* actiune: finishOrderCombined
 
# Parametri
* orders_id = ID-ul comenzii
* serie = seria facturii
* nr_fact = numarul facturii
* awb = numarul de AWB
* idAdresaRidicare = ID-ul adresei de ridicare
* observations = observatii
* products = produse -> array
  * (element din array) = produs -> array
    * (element din sub-array) = datele aferente unui produs 
        * products_price = pretul produsului
        * cantitate = cantitatea produsului
        * tva = tva-ul produsului
        * id_prod_com = ID-ul produsului din comanda
        * deschidere_colet = deschiderea coletului
        * status_livrare = statusul livrarii
          * 0 = neverificat
          * 4 = lipsa stoc
          * 5 = pregatit de livrare
* autogenerateAwb = generarea automata a AWB-ului daca exista date in contul de curier
  * true = string, se doreste generarea automata
  * false = string, nu se doreste generarea automata
# Raspuns
Un obiect cu urmatoarele atribute
* success = 1 => operatiunea a fost executata cu succes 

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Orders/29.finishOrderCombined.php](https://github.com/celdotro/marketplace_examples/blob/master/Orders/29.finishOrderCombined.php)

# Exemplu - JSON
```JSON
{
  "request": {
   "orders_id": 1,
   "serie": "X",
   "nr_fact": 1,
   "awb": "X",
   "idAdresaRidicare": 1,
   "observations": "X",
   "products": [
    {
      "products_price": 1,
      "cantitate": 1,
      "tva": 1,
      "id_prod_com": 1,
      "deschidere_colet": 1,
      "status": 0
    }
   ] ,
   "autogenerateAwb": "True"
  },
  
  "response": {
    "success": 1
  }
}
```