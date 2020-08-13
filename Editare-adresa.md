# Despre
* Editeaza o adresa

# Clasa
celmarket\Admin\AdminAddresses

# Metoda
editAddress

# API
* metoda: admininfo
* actiune: saveAffiliateAddress
 
# Parametri
* id = ID-ul adresei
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
* updated = TRUE

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/5.editAddress.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/5.editAddress.php)

# Exemplu - JSON
```JSON
{
    "request": {
        "address_id": 1234,
        "type": "pickup",
        "county": "Sector 6",
        "city": "Bucuresti",
        "address": "Strada Test, nr. 1",
        "zip": 123456,
        "status": true
    },
  
    "response": {
        "success": true,
        "updated": true
    }
}
```