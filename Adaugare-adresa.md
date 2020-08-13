# Despre
* Adauga o adresa noua

# Clasa
celmarket\Admin\AdminAddresses

# Metoda
addAddress

# API
* metoda: admininfo
* actiune: saveAffiliateAddress
 
# Parametri
* params = datele adresei -> array
    * type = tipul adresei
        * hq = adresa sediu social
        * pickup = adresa ridicare
        * return = adresa retur
    * county = judetul
    * city = orasul
    * address = adresa completa
    * zipcode = codul postal (optional)
    * status = statusul adresei
        * true = activa
        * false = inactiva

# Raspuns
Un obiect cu urmatoarele atribute
* success = TRUE sau FALSE
* added = TRUE

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/4.addAddress.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/4.addAddress.php)

# Exemplu - JSON
```JSON
{
    "request": {
        "type": "pickup",
        "county": "Sector 6",
        "city": "Bucuresti",
        "address": "Strada Test, nr. 1",
        "zip": 123456,
        "status": true
    },
  
    "response": {
        "success": true,
        "added": true
    }
}
```