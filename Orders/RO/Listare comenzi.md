# Despre
* Permite listarea comenzilor care indeplinesc anumite criterii

# Clasa
celmarket\Orders\OrdersList

# Metoda
listOrders

# Parametri
* start = pozitia de pornire a listei de comenzi returnate
* limit = numarul maxim de comenzi returnate
* filters = filtrele aplicate listarii -> array
  * date = filtru aplicat datei -> array
    * from = data de inceput
    * to = data de sfarsit
  * customer = filtru aplicat clientului -> array
    * (element array) = primul filtru -> array
      * name = parte componenta a numelui / nume partial
      * sign = semn de comparare cu numele
        * ee = egal
        * ne = diferit
  * product = filtru aplicat produsului -> array
    * (element array) = primul filtru -> array
      * name = parte componenta a numelui / nume partial
      * sign = semn de comparare cu numele
        * ee = egal
        * ne = diferit
  * order = numarul comenzii
    * null, 0 sau sirul vid duc la neaplicarea filtrului
  * invoice = numarul facturii
    * null, 0 sau sirul vid duc la neaplicarea filtrului
  * order_status = starea comenzii
    * null, 0, **99** sau sirul vid duc la neaplicarea filtrului
* status = (optional) daca este specificat, va lista informatii pentru toate statusul specificat, altfel va lista informatii despre toate statusuruile

# Raspuns
Un obiect cu urmatoarele atribute
* (atribut) = informatii despre comenzile cu un anumit status
  * (denumirea atributului) = numarul statusului
  * (valoarea atributului) = obiect cu urmatoarele atribute
    * limit = numarul maxim de comenzi returnate
    * start = pozitia de inceput a listarii
    * moreavailable = 1 -> mai sunt comenzi nelistate, 0 -> nu mai sunt comenzi nelistate
    * list = lista cu comenzi -> array
      * (element din array) = comanda care indeplineste conditiile din filtru -> obiect
        * customer_company = numele persoanei juridice / fizice a clientului
        * customers_telephone = telefonul clientului
        * data = data comenzii
        * ora = ora comenzii
        * mod_plata = modul de plata
        * status = statusul comenzii
        * valoarecomanda = valoarea comenzii
        * mod_livrare = modul de livrare
        * orders_id = id-ul comenzii
        * id_adresa_afiliat = ID-ul adresei de ridicare a comenzii de catre curier

# Exemplu
> [https://github.com/celdotro/marketplace_examples/blob/master/Orders/2.listOrders.php](https://github.com/celdotro/marketplace_examples/blob/master/Orders/2.listOrders.php)