# Despre
API Wrapper-ul de la CEL.ro foloseste namespace-ul "celmarket".  
Contine 3 script-uri principale: Auth.php, Config.php si Dispatcher.php. Pe langa acestea, contine script-uri specifice fiecarei actiuni si metode grupate in foldere diferite.  

# Informatii despre acces si modalitati de folosire
Mai jos sunt trecute informatiile relevante despre site, API si conexiunea la marketplace. Va rugam sa cititi aceasta rubrica pentru a evita eventualele neintelegeri.
## Accesul la marketplace
* Pentru a preveni accesul neautorizat si a limita consecintele acestuia in cazul in care se produce, fiecare client primeste **o singura conexiune** la marketplace. Fie ca aceasta se face prin site-ul nostru, fie ca se face prin API este alegerea dumneavoastra. Cu toate acestea **nu** pot fi folosite concomitent cele doua.  
* In cazul in care o persoana foloseste marketplace-ul, iar o alta persoana se autentifica pe acelasi cont, prima persoana va fi **deautentificata**. Acest lucru este cel mai usor de observat daca utilizati site-ul.    
* Folosind informatia de mai sus, in cazul in care un tert obtine **acces neautorizat** la contul dumneavoastra, va trebui sa schimbati parola si sa va autentificati cu noua parola pentru a face imposibila conectarea sa cu acelasi token de acces.
## Modalitati de folosire a marketplace-ului
### Site
* **Avantajul** site-ului este acela de a pune la dispozitie un set complet de instrumente pentru gestionarea paginii dumneavoastra de marketplace.  
* **Dezavantajul** consta in faptul ca va trebui sa prelucrati manual datele sau sa le uploadati in fisiere cu format standard acolo unde este cazul.
### API
* **Avantajul** API-ului este de a putea primi date direct din sistemul dumneavoastra. De asemenea, folosind API-ul pe un server detinut de dumneavoastra, puteti gestiona accesul angajatilor, astfel incat se va putea partaja acelasi token de autentificare. Motivul principal pentru care a fost scris API wrapper-ul este ca acesta sa fie integrat in software-ul dumneavoastra astfel incat procesele sa poata fi automatizate, dar si pentru ca mai multi angajati sa-l poata folosi in acelasi timp. 
* **Dezavantajul** API-ului este acela de a fi nevoie de o persoana cu cunostinte de programare pentru a putea face legatura dintre datele si procesele firmei dumneavoastra si marketplace.
### Testare
* Pentru a usura procesul de testare, in fiecare minut (conform timpului masurat de server) se vor aproba/respinge automat toate produsele introduse prin intermediul unui cont de test. Regula de aprobare este urmatoarea:
  * pret <= 5000 = aproba
  * pret > 5000 = respinge

# Structura proiectului
## Namespace-uri si clase
Namespace-ul de baza: **celmarket**

### Config
Contine constante cu datele server-ului de API, precum si o metoda care permite schimbarea adresei catre serverul de demo.
> Link: [https://github.com/celdotro/marketplace/blob/master/src/Config.php](https://github.com/celdotro/marketplace/blob/master/src/Config.php)

### Auth
Un singleton folosit pentru autentificare cu metode predefinite pentru generarea si regenerarea token-ului.  
> Link: [https://github.com/celdotro/marketplace/blob/master/src/Auth.php](https://github.com/celdotro/marketplace/blob/master/src/Auth.php)

### Dispatcher
Aceasta este partea principala a wrapper-ului.
* getGuzzleClient = impune folosirea unei singure conexiuni
* whitelistMethod = verifica daca o metoda este corecta, altfel nu mai contacteaza API-ul in mod inutil  
* send ($method, $action, $data) = functia principala care face urmatoarele
  1. Valideaza metoda, actiunea si datele, apoi construieste un URL bazat pe metoda si actiune
  2. Autentifica utilizatorul
  3. Instantiaza un obiect de tip guzzleClient si face o cerere POST catre serverul de API care contine
     1. Datele primite in al 3-lea parametru  
     2. Token-ul folosit pentru header-ul de autorizare de tip bearer 
  4.  Proceseaza raspunsul pentru a arunca exceptii cu mesaje relevante sau pentru a returna raspunsul cu o forma corecta
> Link: [https://github.com/celdotro/marketplace/blob/master/src/Dispatcher.php](https://github.com/celdotro/marketplace/blob/master/src/Dispatcher.php)

### Namespace-urile actiunilor si metodelor
Actiunile sunt sub-namespace-uri si directoare din structura proiectului care contin fisiere, fiecare dintre acestea descriind o clasa care grupeaza metode relevante.

#### Actiuni
1. AWB
2. Campaigns (ro.: campanii)
3. Invoices (ro.: facturi)
4. Orders (ro.: comenzi)
5. Pages (ro.: pagini)
6. Products (ro.: produse)
7. Admin (informatii administrative)

#### Metode
De obicei metodele contin  
  * verificare pentru integritatea datelor 
  * numele actiunilor si metodelor API-ului
  * setarea si, uneori, procesarea array-ului de date
  * apelarea dispatcher-ului
  * returnarea rezultatului

Pentru mai multe informatii despre fiecare metoda, verificati comentariile care o insotesc. 