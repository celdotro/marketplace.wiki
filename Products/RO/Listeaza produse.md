# Despre
* Returneaza datele aferente produselor al caror nume respecta un anumit tipar. Lista este limitata cu start si limit, dar contine si un camp cu numarul total de astfel de produse.
* Indiferent de limita aleasa, vor fi afisate maxim 10 produse pe apel.

# Clasa
celmarket\Products\ProductsList

# Metoda
listProducts

# Parametri
* start = pozitia de start a listarii
* limit = numarul de produse din lista
* search = cautare in functie de nume
  * sirul de caractere va fi impartit in cuvinte si se vor cauta produsele care le contin in ordinea in care apar in sir
* bypassLimit = precizeaza daca se doreste inlaturarea limitarii numarului de produse returnate (timpul de raspuns poate creste considerabil)
  * true = incalca limitarea numarului de rezultate returnate
  * false = nu incalca limitarea numarului de rezultate returnate 

# Raspuns
Un obiect cu urmatoarele atribute
* limit = numarul de produse returnate
* start = pozitia de start a listei returnate
* moreavailable = mai sunt produse neafisate
* data = produsele -> array
  * (element din array) = datele unui produs
    * pretf = pret furnizor
    * products_model = modelul produslui
    * bonus = valoarea bonusului -> array
      * (element din array) = valoarea unui bonus
    * stoc = valoarea stocului
    * cand = data adaugarii
    * pret_vechi = pretul vechi
    * id_campanie = id-ul campaniei din care face parte
    * pret_promo = pretul promotional calculat pe baza pretului in lei si a discount-ului
    * start = start
    * adaos = adaos comercial
    * pretlei = pretul in lei cu TVA
    * moneda = denumirea monedei
      * USD = Dolar SUA
      * EUR = Euro
      * RON = Leu romanesc
      * lei = Leu romanesc
    * end = sfarsit
    * procesare_in = procesare
    * status = status-ul
    * products_name = numele produsului
    * products_url = adresa url a produslui
    * garantie = durata garantiei in luni pentru persoanele fizice
    * garantie_pj = durata garantiei in luni pentru persoanele juridice
    * url = url-ul
    * pret_promo = pret promotional pentru produs
    * products_description = descrierea produsului
      * descrierrea este encodata in base64
    * link = link-ul catre produs
      * incepe cu **test.cel.ro** daca se foloseste un utilizator de test
      * incepe cu **www.cel.ro** daca este live
    * charact = caracteristicile produsului -> array
      * (element din array) = caracteristica
        * (cheie) = denumirea caracteristicii
        * (valoare) = valorile caracteristicii -> array
          * (element din array) = o valoare a unei caracteristici
* count = numarul total de produse care indeplinesc conditiile din filtru

# Exemplu
> [https://github.com/celdotro/marketplace_examples/blob/master/Products/2.listProducts.php](https://github.com/celdotro/marketplace_examples/blob/master/Products/2.listProducts.php)