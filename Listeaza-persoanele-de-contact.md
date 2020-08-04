# Despre
* Listeaza toate persoanele de contact

# Clasa
celmarket\Admin\AdminContacts

# Metoda
getContacts

# API
* metoda: admininfo
* actiune: getAffiliateContacts
 
# Parametri
(Niciun parametru)

# Raspuns
Un obiect cu urmatoarele atribute
* list = lista de contacte -> array
    * (element din  array) = un contact -> obiect
        * id = ID-ul contactului
        * type = tipul contactului
            * admin = Reprezentant legal
            * tehnic = Tehnic
            * sales = Vanzari
            * financial = Financiar
            * op = Operational
            * shipping = Livrari
        * name = numele persoanei de contact
        * phone = numarul de telefon
        * email = adresa de email
        * status = status persoana contact
            * 1 = persoana de contact este activa
            * 0 = persoana de contact este inactiva
* page = numarul paginii
* total = numarul total de contacte
* limit = limita pe pagina

# Exemplu - PHP
<!-- > [https://github.com/celdotro/marketplace_examples/blob/master/Admin/6.listAddresses.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/6.listAddresses.php) -->

# Exemplu - JSON
```JSON
{
    "request": {},

    "response": {
        "list": [
            {
                "id": 1,
                "type": "shipping",
                "name": "Ion Popescu",
                "phone": "0724123456",
                "email": "test@example.com",
                "status": 1
            }
        ],
        "page": 1,
        "total": 1,
        "limit": 25
    }
}
```