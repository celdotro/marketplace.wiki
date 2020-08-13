# Despre
* Listeaza toate adresele

# Clasa
celmarket\Admin\AdminAddresses

# Metoda
getAddresses

# API
* metoda: admininfo
* actiune: getAffiliateAddresses
 
# Parametri
(Niciun parametru)

# Raspuns
Un array cu urmatoarele elemente
* (element din  array) = o adresa -> obiect
    * id = ID-ul adresei
    * type = tipul adresei
        * hq = sediu social
        * pickup = adresa de ridicare
        * return = adresa de retur
    * county = judetul
    * city = orasul
    * address = adresa completa
    * zip = codul postal
    * favorite = adresa favorita
        * 1 = adresa este favorita
        * 0 = adresa nu este favorita
    * status = status adresa
        * 1 = adresa este activa
        * 0 = adresa este inactiva
    * added = data adaugarii (Y-m-d H:i:s)

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/6.listAddresses.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/6.listAddresses.php)

# Exemplu - JSON
```JSON
{
    "request": {},

    "response": [
        {
            "id": 1,
            "type": "pickup",
            "county": "Sector 1",
            "city": "Bucuresti",
            "address": "Strada Test, nr. 1",
            "zip": 123456,
            "favorite": 0,
            "status": 1,
            "added": "2020-07-17 16:45:02",
        }
    ]
}
```