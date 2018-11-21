# Despre
* Generare cupon

# Clasa
celmarket\Campaigns\CampaignsEdit

# Metoda
generateCoupons

# API
* metoda: Coupons
* actiune: generateCoupons

# Parametri
* campaignId = ID-ul campaniei
* couponsNumber = numarul cuponului

# Raspuns
Un obiect cu urmatoarele atribute
* success = 1 -> operatia a fost executata cu succes

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/12.generateCoupon.php](https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/12.generateCoupon.php)
# Exemplu - JSON
```JSON
{
  "request": {
    "campaignId": 1,
    "couponsNumber": 1
  },
  
  "response": {
    "success": 1
  }
}
```