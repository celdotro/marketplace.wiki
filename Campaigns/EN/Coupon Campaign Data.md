# About
* Get coupon campaign data

# Class
celmarket\Campaigns\CampaignsInfo

# Method
getCouponCampaign

# API
* method: Coupons
* action: getCouponCampaign

# Parameters
* campaignId = campaign's ID

# Response
An object with the following attributes
* details = details
  * description = campaign description
  * discountType = discount type
  * value = coupon's value
  * minOrder = minimum order
  * totalUtilize = total number of uses
  * userUtilize = total number of uses for a user
  * dateStart = beginning date
  * dateEnd = ending date
  * domainRestriction = domain restriction
  * productRestrictions = product restrictions
  * active = is active
  * name = campaign name
* restrictions = restrictions
  * category = category restrictions -> array
  * manufacturer = manufacturer -> array
  * product = products -> array
* coupons = coupons -> array
  * (array element) = coupon
    * coupon_id = coupon's ID
    * campaign_id = campaign's ID
    * coupon_code = coupon's code
    * status = coupon's status
    * added = adding date
    * custom_amount = custom amount
    * custom_expire = custom end date
    * customers_restriction = clients restrictions
    * customers_id = client's ID
    * uses = uses

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/10.getCouponCampaign.php](https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/10.getCouponCampaign.php)

# Example - JSON
```JSON
{
  "request": {
    "campaignId": 1
  },
  
  "response": {
    "details": {
      "description": "X",
      "discountType": "X",
      "value": 1,
      "minOrder": 1,
      "totalUtilize": 1,
      "userUtilize": 1,
      "dateStart": "X",
      "dateEnd": "X",
      "domainRestriction": "X",
      "productRestrictions":[],
      "active": 0,
      "name": "X"
    },
    "restrictions": {
      "category": [],
      "manufacturer": [],
      "product": []
    },
    "coupons":[
      {
        "coupon_id": 1,
        "campaign_id": 1,
        "coupon_code": "X",
        "status": 0,
        "added": "X",
        "custom_amount": 1,
        "custom_expire": "X",
        "customers_restriction": 0,
        "customers_id": 0,
        "uses": 1
      }
    ]
  }
}
```