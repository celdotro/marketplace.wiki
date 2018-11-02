# Despre
* Citirea datelor campaniei
* Filtrarea si afisarea produselor aferente
* Filtrarea si afisarea produselor disponibile
* **Atentie!** Se returneaza maxim 10 produse din fiecare categorie

# Clasa
celmarket\Campaigns\CampaignsInfo

# Metoda
readCampaign

# API
* metoda: campaign
* actiune: readCampaign
 
# Parametri
* numecampanie = numele campaniei
* products = produse din campanie -> array
  * start = pozitia de inceput a listarii
  * limit = numarul maxim de produse returnate
  * search = cautare -> array
    * byName = cautare in functie de nume
* avialableProducts = produse disponibile -> array
  * start = valoarea de start a listei returnate
  * limit = numarul maxim de produse returnate
  * search = cautare -> array
    * byName = cautare in functie de nume

# Raspuns
Un obiect cu urmatoarele atribute
* campaign = campania -> array
  * found = 1 -> a fost gasita, 0 -> nu a fost gasita
  * data = datele campaniei -> array
    * numecampanie = numele campaniei
    * reducere = valoarea reducerii
    * data creare = data crearii campaniei
    * datastart = data de inceput
    * dataend = data de sfarsit
    * id_campanie = ID-ul campaniei
* products = produsele din campanie
  * limit = numarul maxim de produse returnate
  * start = pozitia de inceput a listarii
  * moreavailable = 1 -> mai sunt produse nelistate, 0 -> nu mai sunt produse nelistate
  * data = datele produselor -> array
    * (element din array) = datele produsului -> obiect
      * id_furnizor = id-ul furnizorului / afiliatului (al celui care foloseste API-ul)
      * pretf = pret furnizor
      * moneda = denumirea monedei
        * USD = Dolar SUA
        * EUR = Euro
        * RON = Leu romanesc
        * lei = Leu romanesc
      * pretlei = pretul in lei cu TVA
      * adaos = adaos comercial
      * products_model = modelul produslui
      * principal = 1 -> este principal, 0 -> nu este principal
      * bonus = produsele bonus -> array
        * (element din array) = modelul unui produs oferit ca bonus -> obiect
          * products_name = numele produsului
          * products_model = modelul produsului
      * stoc = valoarea stocului
      * cand = data adaugarii
      * pret_vechi = pretul vechi
      * id_campanie = id-ul campaniei din care face parte
      * pret_promo = pretul promotional calculat pe baza pretului in lei si a discount-ului
      * start = start
      * end = sfarsit
      * procesare_in = procesare
      * comType = tip
      * status = status-ul
      * pret_promo = pret promotional pentru produs
      * products_name = numele produsului
      * products_status = statusul produsului
      * manufacturers_name = numele producatorului
      * stoc = stoc limitat
        * -1 = infinit
  * count = numarul total de produse care corespund regulilor
* availableProducts = produsele disponibile (altele decat cele din campanie)
  * limit = numarul maxim de produse returnate
  * start = pozitia de inceput a listarii
  * moreavailable = 1 -> mai sunt produse nelistate, 0 -> nu mai sunt produse nelistate
  * data = datele produselor -> array
    * (element din array) = datele produsului -> obiect
      * id_furnizor = id-ul furnizorului / afiliatului (al celui care foloseste API-ul)
      * pretf = pret furnizor
      * moneda = denumirea monedei
        * USD = Dolar SUA
        * EUR = Euro
        * RON = Leu romanesc
        * lei = Leu romanesc
      * pretlei = pretul in lei cu TVA
      * adaos = adaos comercial
      * products_model = modelul produslui
      * principal = 1 -> este principal, 0 -> nu este principal
      * bonus = valoarea bonusului
      * stoc = valoarea stocului
      * cand = data adaugarii
      * pret_vechi = pretul vechi
      * id_campanie = id-ul campaniei din care face parte
      * pret_promo = pretul promotional calculat pe baza pretului in lei si a discount-ului
      * start = start
      * end = sfarsit
      * procesare_in = procesare
      * comType = tip
      * status = status-ul
      * pret_promo = pret promotional pentru produs
      * products_name = numele produsului
      * products_status = statusul produsului
      * manufacturers_name = numele producatorului
  * count = numarul total de produse care corespund regulilor

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/3.readCampaign.php](https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/3.readCampaign.php)

# Exemplu - JSON
```JSON
{
  "request": {
    "numecampanie": "X",
    "products":{
      "start": 0,
      "limit": 1,
      "search":{
      "byName": "X"
      }
    },
    "availableProducts": {
      "start": 0,
      "limit": 1,
      "search":{
        "byName": "X"
      }
    }
  },
  
  "response": {
    "campaign": {
      "found": 0,
      "data": {
        "numecampanie": "X",
        "reducere": "X",
        "datacreare": "01-01-2018",
        "datastart": "01-01-2018",
        "dataend": "01-01-2018"    
      }
    },
    "products": {
      "limit": 1,
      "start": 0,
      "moreavailable": 0,
      "data": [
        {
          "id_furnizor": 1,
          "pretf": 1,
          "moneda": "X",
          "pretlei": 1,
          "adaos": 1,
          "products_model": "X",
          "principal": 0,
          "bonus":[
            {
              "products_name": "X",
              "products_model": "X"
            }
          ],
          "stoc": 0,
          "cand": "01-01-2018",
          "pret_vechi": 1,
          "id_campanie": 1,
          "pret_promo": 1,
          "start": "01-01-2018",
          "end": "01-01-2018",
          "procesare_in": "X",
          "comType": "X",
          "status": 0,
          "pret_promo": 1,
          "products_name": "X",
          "manufacturers_name": "X"
        }
      ],
      "count": 1
    },
    "availableProducts":{
      "limit": 1,
            "start": 0,
            "moreavailable": 0,
            "data": [
              {
                "id_furnizor": 1,
                "pretf": 1,
                "moneda": "X",
                "pretlei": 1,
                "adaos": 1,
                "products_model": "X",
                "principal": 0,
                "bonus":[
                  {
                    "products_name": "X",
                    "products_model": "X"
                  }
                ],
                "stoc": 0,
                "cand": "01-01-2018",
                "pret_vechi": 1,
                "id_campanie": 1,
                "pret_promo": 1,
                "start": "01-01-2018",
                "end": "01-01-2018",
                "procesare_in": "X",
                "comType": "X",
                "status": 0,
                "pret_promo": 1,
                "products_name": "X",
                "manufacturers_name": "X"
              }
            ],
            "count": 1
    }
  }
}
```