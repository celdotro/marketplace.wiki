# Despre
* Preia date cupon

# Clasa
celmarket\Campaigns\CampaignsInfo

# Metoda
getCouponData

# API
* metoda: Coupons
* actiune: getCouponData

# Parametri
* couponId = ID-ul cuponului

# Raspuns
Un obiect cu urmatoarele atribute
* coupon = datele cuponului
  * type = tipul cuponului
  * start_date = data de inceput
  * expire_date = data de sfarsit
  * amount = valoarea cuponului
  * minimum_order = comanda minima
  * uses_per_coupon = numarul de folosiri pe cupon
  * uses_per_user = numarul de folosiri pe utilizator
  * domain_restrict = restrictia pe domeniu
  * description = descriere
  * name = nume
  * cumulabil = daca este cumulabil
  * active = activ
  * coupon_name = numele cuponului
  * coupon_description = descrierea cuponului

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/15.getCouponData.php](https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/15.getCouponData.php)

# Exemplu - JSON
```JSON
{
  "request": {
    "couponId": 1
  },
  
  "response": {
    "coupon": {
      "type": "X",
      "start_date": "X",
      "expire_date": "X",
      "amount": 1,
      "minimum_order": 1,
      "uses_per_coupon": 1,
      "uses_per_user": 1,
      "domain_restrict": "X",
      "description": "X",
      "name": "X",
      "cumulabil": "X",
      "active": "X",
      "coupon_name": "X",
      "coupon_description": "X"
    }
  }
}
```