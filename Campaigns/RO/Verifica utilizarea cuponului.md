# Despre
* Verifica utilizarea cuponului

# Clasa
celmarket\Campaigns\CampaignsInfo

# Metoda
checkCouponUsage

# API
* metoda: Coupons
* actiune: checkCouponUsage

# Parametri
* campaignId = ID-ul campaniei
* couponId = ID-ul cuponului

# Raspuns
Un obiect cu urmatoarele atribute
* coupons = cupoane -> array
  * (element din array) = cupon
    * coupon_id = ID-ul cuponului,
    * customer_id = ID-ul clientului
    * order_id = ID-ul comenzii

# Exemplu - PHP

# Exemplu - JSON
```JSON
{
  "request": {
    "campaignId": 1,
    "couponId": 1
  },
  
  "response": {
    "coupons": [
      {
        "coupon_id": 1,
        "customer_id": 1,
        "order_id": 1
      }
    ]
  }
}
```