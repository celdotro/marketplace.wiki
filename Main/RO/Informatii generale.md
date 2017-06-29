# Despre
API Wrapper-ul de la CEL.ro foloseste namespace-ul "celmarket".  
Contine 3 script-uri principale: Auth.php, Config.php si Dispatcher.php. Pe langa acestea, contine script-uri specifice fiecarei actiuni si metode grupate in foldere diferite.  

# Namespace-uri si clase
Namespace-ul de baza: **celmarket**

## Config
Contine constante cu datele server-ului de API.
> Link: [https://github.com/celdotro/marketplace/blob/master/src/Config.php](https://github.com/celdotro/marketplace/blob/master/src/Config.php)

## Auth
Un singleton folosit pentru autentificare cu metode predefinite pentru generarea si regenerarea token-ului.  
> Link: [https://github.com/celdotro/marketplace/blob/master/src/Auth.php](https://github.com/celdotro/marketplace/blob/master/src/Auth.php)

## Dispatcher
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

## Namespace-urile actiunilor si metodelor
Actiunile sunt sub-namespace-uri si directoare din structura proiectului care contin fisiere, fiecare dintre acestea descriind o clasa care grupeaza metode relevante.

### Actiuni
1. AWB
2. Campaigns (ro.: campanii)
3. Invoices (ro.: facturi)
4. Orders (ro.: comenzi)
5. Pages (ro.: pagini)
6. Products (ro.: produse)

### Metode
De obicei metodele contin  
  * verificare pentru integritatea datelor 
  * numele actiunilor si metodelor API-ului
  * setarea si, uneori, procesarea array-ului de date
  * apelarea dispatcher-ului
  * returnarea rezultatului

Pentru mai multe informatii despre fiecare metoda, verificati comentariile care o insotesc. 