# Despre
* Citirea datelor campaniei
* Filtrarea si afisarea produselor aferente
* Filtrarea si afisarea produselor disponibile
* **Atentie!** Se returneaza maxim 10 produse din fiecare categorie

# Clasa
celmarket\Campaigns\CampaignsInfo

# Metoda
readCampaign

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
  * count = numarul total de produse care corespund regulilor
* availableProducts = produsele disponibile (altele decat cele din campanie)
  * limit = numarul maxim de produse returnate
  * start = pozitia de inceput a listarii
  * moreavailable = 1 -> mai sunt produse nelistate, 0 -> nu mai sunt produse nelistate
  * data = datele produselor -> array
    * (element din array) = datele produsului -> obiect
      * products_id = id-ul produsului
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

# Exemplu
> [https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/3.readCampaign.php](https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/3.readCampaign.php)