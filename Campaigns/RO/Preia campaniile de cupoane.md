# Despre
* Preia toate campaniile de cupoane

# Clasa
celmarket\Campaigns\CampaignsInfo

# Metoda
getCouponCampaigns

# API
* metoda: Coupons
* actiune: getCouponCampaigns

# Parametri
* (niciun parametru)

# Raspuns
Un obiect cu urmatoarele atribute
* campanii -> array
  * (element din array) = campanie
    * id = ID-ul campaniei
    * name = numele campaniei
    * descritpion = descrierea campaniei
    * start_date = data de inceput
    * expire_date = data de sfarsit
    * type = tipul campaniei
    * amount = suma
    * minimum_order = comanda minima pentru aplicarea cuponului
    * uses_per_coupon = numarul de folosiri pentru fiecare cupon
    * uses_per_user = numarul de cupoane pentru fiecare utilizator
    * domain_restrict = restrictii pentru un anumit domeniu
    * products_weight = campania produsului
    * active = este activ
    * cumulabil = este cumulabil
    * fid = ID-ul afiliatului


# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/9.getCouponCampaigns.php](https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/9.getCouponCampaigns.php)

# Exemplu - JSON
```JSON
{
  "request": {
    
  },
  
  "response": [
      {
        "id": 1,
        "name": "X",
        "description": "X",
        "start_date": "X",
        "expire_date": "X",
        "type": "X",
        "amount": 1,
        "minimum_order": 1,
        "uses_per_coupon": 1,
        "uses_per_user": 1,
        "domain_restrict": "X",
        "products_weight": "X",
        "active": 0,
        "cumulabil": "X",
        "fid": 1
      }
  ]
}
```