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
  * group_by_status = true sau nesetat, daca se doreste gruparea in functie de status (implicit), false, altfel
  * order_by_date_purchased = nesetat, va folosi ordonare descrescatoare in functie de orders_id, DESC, ordonare descrescatoare in functie de date_purchased, ASC ordonare crescatoare in functie de date_purchased
  * min_order = nesetat sau 0, nu va pune un minim comenzii si va sorta descrescator in functie de orders_id, altfel va impune un id minim de comanda si va sorta crescator in functie de orders_id  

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
        * data = data comenzii
        * ora = ora comenzii
        * mod_plata = modul de plata
        * status = statusul comenzii
        * valoarecomanda = valoarea comenzii
        * mod_livrare = modul de livrare
        * orders_id = id-ul comenzii
        * id_adresa_afiliat = ID-ul adresei de ridicare a comenzii de catre curier
        * source = site-ul de origine al comenzii

# Exemplu
> [https://github.com/celdotro/marketplace_examples/blob/master/Orders/2.listOrders.php](https://github.com/celdotro/marketplace_examples/blob/master/Orders/2.listOrders.php)