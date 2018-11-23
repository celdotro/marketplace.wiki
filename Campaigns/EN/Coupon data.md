# About
* Get coupon data

# Class
celmarket\Campaigns\CampaignsInfo

# Method
getCouponData

# API
* method: Coupons
* action: getCouponData

# Parameters
* couponId = coupon's ID

# Response
An object with the following attributes
* coupon = coupon's data
  * type = coupon's type
  * start_date = start date
  * expire_date = end date
  * amount = coupon's value
  * minimum_order = minimum order
  * uses_per_coupon = number of uses per coupon
  * uses_per_user = number of uses per user
  * domain_restrict = domain restriction
  * description = description
  * name = name
  * cumulabil = is cumulable
  * active = active
  * coupon_name = coupon's name
  * coupon_description = coupon's description
  
# Example - PHP

# Example - JSON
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