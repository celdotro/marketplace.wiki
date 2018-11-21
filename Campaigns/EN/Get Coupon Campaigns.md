# About
* Retrieves a list of coupon campaigns

# Class
celmarket\Campaigns\CampaignsInfo

# Method
getCouponCampaigns

# API
* method: Coupons
* action: getCouponCampaigns

# Parameters
* (none)

# Response
An object with the following attributes
* campaigns -> array
  * (array element) = campaign
    * id = campaign's ID
    * name = campaign's name
    * descritpion = campaign's description
    * start_date = start date
    * expire_date = end date
    * type = campaign type
    * amount = amount
    * minimum_order = minimum order for the coupon to apply
    * uses_per_coupon = number of uses for each coupon
    * uses_per_user = number of coupons used for each user
    * domain_restrict = restriction for a specified domain
    * products_weight = product's weight
    * active = is active
    * cumulabil = can be added with others
    * fid = affiliate's ID

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/9.getCouponCampaigns.php](https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/9.getCouponCampaigns.php)

# Example - JSON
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