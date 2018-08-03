# Despre
* Listeaza datele unei comenzi

# Clasa
celmarket\Orders\OrdersData

# Metoda
getOrderInfo

# Parametri
* order = id-ul comenzii

# Raspuns
Un obiect cu urmatoarele atribute
* id_comanda = id-ul comenzii
* data = data comenzii
* ora = ora comenzii
* data_livrare = data livrarii
* mod_plata = modul de plata
* observatii_cmd = observatiile clientului
* valoarecomanda = valoarea comenzii
* nume_firma = numele persoanei juridice / fizice
* billing_info = adresa de facturare
* delivery_info = adresa de livrare
* avans_confirmat = confirmarea avansului
  * 0 = neconfirmat
  * 1 = confirmat
* platit = informatii plata
* status = informatii status
* mod_livrare = modul de livrare
* colete = numar de colete
* kg = numar de kilograme
  * -1 = se livreaza sub forma unui plic
* sambata = livrare sambata
* id_adresa_afiliat = ID-ul adresei afiliatului
* source = site-ul de origine al comenzii
* customers = datele clientului -> obiect
  * name = nume client
  * customer_company = numele persoanei juridice / fizice a clientului
* products = informatii referitoare la produse -> array
  * (element din array) = date ale unui produs -> obiect
    * id_prod_com = id-ul de comanda al produsului (id unic indiferent de comanda)
    * id_comanda = id-ul comenzii
    * product_name = numele produsului
    * furnizor = numele furnizorului / afiliatului (al celui care foloseste API-ul)
    * disp_furnizor = dispozitii furnizor
    * data_rezervarii = data la care s-a facut rezervarea
    * data_comenzii = data la care s-a efectuat comanda
    * cantitate = cantitatea comandata
    * disponibilitate = disponibilitatea produslui
    * observatii = observatiile produslui
    * data_sosirii = data la care produsul a sosit
    * sosit = daca a sosit produsul
      * 1 = a sosit
      * 0 = nu a sosit
    * status = status produs
    * products_price = pretul produsului
    * products_price_lei = pretul in lei al produslui
    * tva = valoarea procentuala a TVA-ului aferent produsului
    * moenda = denumirea monedei in care este exprimat pretul produsului
      * USD = Dolar SUA
      * EUR = Euro
      * RON = Leu romanesc
      * lei = Leu romanesc
    * termen_rezervare = termenul de rezervare al produsului
    * cantitate_disponibila = cantitatea disponibila din produs
    * tip = tipul produsului
    * cantitate_primita = cantitatea primita din produs
    * tip_stoc = tipul stocului
    * id_parent = id-ul parintelui produsului
    * cantitate_disponibila_stoc = cantitatea disponibila in stoc
    * cantitate_ceruta = cantitatea care a fost ceruta
    * id_cerere = id-ul cererii
    * termen = termenul produsului
    * deschidere colet = daca se doreste deschiderea coletului
      * 0 = nu se doreste deschdierea coletului
      * 1 = se doreste deschiderea coletului
    * status_livrare = statusul livrarii
    * products_model = modelul produsului
  * comments = comentariile clientului -> array
    * (element din array) = comentariu
  * nr_factura = numarul facturii
  * awb = detaliile AWB-ului -> obiect
    * num = numarul AWB-ului
    * status = statusul AWB-ului
      * 0 = neverificat
      * 4 = lipsa stoc
      * 5 = pregatit de livrare
* observations = observatiile comenzii
* data_factura = data de import a facturii
* payment_messages = mesaje legate de plata -> array
  * (element din array) = mesaj legat de plata
    * at = data
    * msg = mesaj

# Exemplu
> [https://github.com/celdotro/marketplace_examples/blob/master/Orders/3.getOrderInfo.php](https://github.com/celdotro/marketplace_examples/blob/master/Orders/3.getOrderInfo.php)