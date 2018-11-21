# Despre
* Schimbare status cupon

# Clasa
celmarket\Campaigns\CampaignsEdit

# Metoda
toggleCouponStatus

# API
* metoda: Coupons
* actiune: toggleCouponStatus

# Parametri
* campaignId = ID-ul campaniei
* couponId = ID-ul cuponului
* status = noul status

# Raspuns
Un obiect cu urmatoarele atribute
* success = 1 -> operatia a fost executata cu succes

# Exemplu - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/13.toggleCouponStatus.php](https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/13.toggleCouponStatus.php)

# Exemplu - JSON
```JSON
{
  "request": {
    "campaignId": 1,
    "couponId": 1,
    "status": 1
  },
  
  "response": {
    "success": 1
  }
}
```