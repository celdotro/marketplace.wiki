# About
* Check coupon's usage

# Class
celmarket\Campaigns\CampaignsInfo

# Method
checkCouponUsage

# API
* method: Coupons
* action: checkCouponUsage

# Parameters
* campaignId = campaign's ID
* couponId = coupon's ID

# Response
An object with the following attributes
* coupons = coupons -> array
  * (array element) = coupon
    * coupon_id = coupon's ID,
    * customer_id = client's ID
    * order_id = order's ID


# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/14.checkCouponUsage.php](https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/14.checkCouponUsage.php)

# Example - JSON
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