# About
* Add new coupon campaign

# Class
celmarket\Campaigns\CampaignsCreate

# Method
saveCouponsCampaign

# API
* method: Coupons
* action: saveCouponsCampaign

# Parameters
* name = campaign's name
* description = campaign's description
* discountType = discount type
* value = value
* minOrder = minimum order
* totalUtilize = total number of uses
* userUtilize = total number of uses for user
* dateStart = beginning date
* dateEnd = ending date
* domainRestriction = domain restrictions
* productRestrictions = product restrictions -> array

# Response
An object with the following attributes
* status = 1 -> operation was successfully executed

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/11.saveCouponsCampaign.php](https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/11.saveCouponsCampaign.php)

# Example - JSON
```JSON
{
  "request": {
    "name": "X,",
    "description": "X",
    "discountType": "X",
    "value": 1,
    "minOrder": 1,
    "totalUtilize": 1,
    "userUtilize": 1,
    "dateStart": "X",
    "dateEnd": "X",
    "domainRestriction": "X",
    "productRestrictions": []
  },
  
  "response": {
    "status": 1
  }
}
```