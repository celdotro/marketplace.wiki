# CEL.ro: Marketplace
[![Latest Stable Version](https://poser.pugx.org/celdotro/marketplace/v/stable?format=flat-square)](https://packagist.org/packages/celdotro/marketplace)
[![Total Downloads](https://poser.pugx.org/celdotro/marketplace/downloads?format=flat-square)](https://packagist.org/packages/celdotro/marketplace)
[![GitHub license](https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square)](https://raw.githubusercontent.com/celdotro/marketplace/master/LICENSE)
[![Latest Unstable Version](https://poser.pugx.org/celdotro/marketplace/v/unstable?format=flat-square)](https://packagist.org/packages/celdotro/marketplace#dev-master)

[![GitHub issues](https://img.shields.io/github/issues/celdotro/marketplace.svg?style=flat-square)](https://github.com/celdotro/marketplace/issues)
[![GitHub stars](https://img.shields.io/github/stars/celdotro/marketplace.svg?style=flat-square)](https://github.com/celdotro/marketplace/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/celdotro/marketplace.svg?style=flat-square)](https://github.com/celdotro/marketplace/network)

# Despre
Acest WIKI se adreseaza programatorilor care doresc sa implementeze API Wrapper-ul de la CEL.ro pentru a face o legatura directa intre aplicatiile proprii si CEL Marketplace.  

In acest WIKI sunt prezentate instructiunile generale legate de utilizarea wrapper-ului. Pentru exemple implementate in PHP puteti consulta: [https://github.com/celdotro/marketplace_examples](https://github.com/celdotro/marketplace_examples)

# Structura
WIKI-ul este structurat pe 2 nivele:
1. Acest nivel cuprinde, de obicei, informatii generale legate de functionalitate si o lista a metodelor implementate de API. Exceptiile sunt instructiunile de instalare si informatiile generale.
2. Acest nivel cuprinde 4 parti:  
   1. Despre = prezentare generala a functionalitatii  
   2. Clasa = clasa folosita din wrapper (cu namespace)
   3. Metoda = metoda apelata din clasa
   4. Parametri = detalii despre parametrii care trebuie trimisi  
   5. Raspuns = raspunsul primit ca urmare a apelarii metodei API-ului  
   6. Exemplu = link catre exemplul din [marketplace_examples](https://github.com/celdotro/marketplace_examples)  

# Cuprins
* [Instalare](https://github.com/celdotro/marketplace/wiki/Instalare)
* [Informatii generale](https://github.com/celdotro/marketplace/wiki/Informatii-generale)
* [AWB](https://github.com/celdotro/marketplace/wiki/AWB-(ro))
  * [Adaugare](https://github.com/celdotro/marketplace/wiki/Creare-AWB)
  * [Stergere](https://github.com/celdotro/marketplace/wiki/Stergere-AWB)
  * [Listare](https://github.com/celdotro/marketplace/wiki/Listare-AWB)
* [Campanii](https://github.com/celdotro/marketplace/wiki/Campanii-(ro))
  * [Adaugare campanie](https://github.com/celdotro/marketplace/wiki/Adaugare-campanie)
  * [Salvare campanie](https://github.com/celdotro/marketplace/wiki/Salvare-campanie)
  * [Citire campanie](https://github.com/celdotro/marketplace/wiki/Citire-campanie)
  * [Adaugare produs in campanie](https://github.com/celdotro/marketplace/wiki/Adaugare-produs-in-campanie)
  * [Salvare produs in campanie](https://github.com/celdotro/marketplace/wiki/Salvare-produs-in-campanie)
  * [Eliminare produs din campanie](https://github.com/celdotro/marketplace/wiki/Eliminare-produs-din-campanie)
  * [Listare campanii active](https://github.com/celdotro/marketplace/wiki/Listare-campanii-active)
* [Facturi](https://github.com/celdotro/marketplace/wiki/Facturi-(ro))
  * [Generare factura](https://github.com/celdotro/marketplace/wiki/Generare-factura)
  * [Printare factura](https://github.com/celdotro/marketplace/wiki/Printare-factura)
  * [Stergere factura](https://github.com/celdotro/marketplace/wiki/Stergere-factura)
* [Comenzi](https://github.com/celdotro/marketplace/wiki/Comenzi)
  * [Listare](https://github.com/celdotro/marketplace/wiki/Listare-comenzi)
  * [Actualizare](https://github.com/celdotro/marketplace/wiki/Actualizare-comenzi)
  * [Datele unei comenzi](https://github.com/celdotro/marketplace/wiki/Datele-comenzii)
  * [Anulare](https://github.com/celdotro/marketplace/wiki/Anularea-comenzii)
  * [Sumar](https://github.com/celdotro/marketplace/wiki/Sumar-comenzi)
  * [Setare date AWB](https://github.com/celdotro/marketplace/wiki/Setare-date-AWB)
  * [Adaugarea de noi produse in comanda](https://github.com/celdotro/marketplace/wiki/Adaugarea-de-noi-produse-in-comanda)
  * [Stergerea unui model de produs din comanda](https://github.com/celdotro/marketplace/wiki/Stergerea-unui-model-de-produs-din-comanda)
  * [Confirmare comanda](https://github.com/celdotro/marketplace/wiki/Confirmare-comanda)
  * [Listare statusuri anulare](https://github.com/celdotro/marketplace/wiki/Listare-statusuri-anulare)
  * [Verifica plata pentru comanda](https://github.com/celdotro/marketplace/wiki/Verifica-plata-pentru-comanda)
  * [Reactiveaza comanda](https://github.com/celdotro/marketplace/wiki/Reactiveaza-comanda)
  * [Preluare lista statusuri pentru comenzi](https://github.com/celdotro/marketplace/wiki/Preluare-lista-de-statusuri-pentru-comenzi)
* [Pagini](https://github.com/celdotro/marketplace/wiki/Pagini-(ro))
  * [Listeaza categorii](https://github.com/celdotro/marketplace/wiki/Listare-Pagini)
  * [Salvare](https://github.com/celdotro/marketplace/wiki/Salvare-pagina)
  * [Stergere](https://github.com/celdotro/marketplace/wiki/Stergere-pagini)
* [Produse](https://github.com/celdotro/marketplace/wiki/Produse-(ro))
  * [Listare categorii](https://github.com/celdotro/marketplace/wiki/Listeaza-categorii)
  * [Listare produse](https://github.com/celdotro/marketplace/wiki/Listeaza-produse)
  * [Import produse](https://github.com/celdotro/marketplace/wiki/Import-produse)
  * [Adaugare bonus](https://github.com/celdotro/marketplace/wiki/Adauga-bonus)
  * [Listare bonus](https://github.com/celdotro/marketplace/wiki/Listeaza-bonus)
  * [Stergere bonus](https://github.com/celdotro/marketplace/wiki/Stergere-bonus)
  * [Actualizare date](https://github.com/celdotro/marketplace/wiki/Actualizeaza-date-produs)
  * [Listeaza caracteristicile unei categorii](https://github.com/celdotro/marketplace/wiki/Listeaza-caracteristicile-unei-categorii)
  * [Adauga noi valori unei caracteristici](https://github.com/celdotro/marketplace/wiki/Adauga-noi-valori-unei-caracteristici)
  * [Listeaza filtre](github.com/celdotro/marketplace/wiki/Listeaza-filtre)
  * [Listeaza caracteristicile obligatorii ale unei categorii](https://github.com/celdotro/marketplace/wiki/Listeaza-caracteristicile-obligatorii-ale-unei-categorii)
* [Email](https://github.com/celdotro/marketplace/wiki/Email-(RO))
    * [Listare email-uri predefinite pentru comenzi](https://github.com/celdotro/marketplace/wiki/Listare-email-uri-predefinite-pentru-comenzi)
    * [Preia email-urile unui client pentru o comanda](https://github.com/celdotro/marketplace/wiki/Preia-email-urile-unui-client-pentru-o-comanda)
    * [Trimite email aferent comenzii](https://github.com/celdotro/marketplace/wiki/Trimitere-email-aferent-comenzii)
    * [Trimite email personalizat aferent comenzii](https://github.com/celdotro/marketplace/wiki/Trimitere-email-personalizat-aferent-comenzii)
* [Informatii administrative](https://github.com/celdotro/marketplace/wiki/Informatii-administrative)
  * [Date plati facturi](https://github.com/celdotro/marketplace/wiki/Date-plati-facturi)
  * [Date plati pentru o factura](https://github.com/celdotro/marketplace/wiki/Date-plati-pentru-o-factura)
  * [Istoric importuri](https://github.com/celdotro/marketplace/wiki/Istoric-importuri)
  * [Adaugare adresa](https://github.com/celdotro/marketplace/wiki/Adaugare-adresa)
  * [Editare adresa](https://github.com/celdotro/marketplace/wiki/Editare-adresa)
  * [Listare adrese](https://github.com/celdotro/marketplace/wiki/Listare-adrese)
  * [Stergere adresa](https://github.com/celdotro/marketplace/wiki/Stergere-adresa)
  * [Actualizeaza informatiile contului](https://github.com/celdotro/marketplace/wiki/Actualizare-informatii-cont)