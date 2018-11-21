# About
* Coupon generation

# Class
celmarket\Campaigns\CampaignsEdit

# Method
generateCoupons

# API
* method: Coupons
* action: generateCoupons

# Parameters
* campaignId = campaign's ID
* couponsNumber = coupon's number

# Response
An object with the following attributes
* success = 1 -> operation was successfully executed

# Example - PHP

# Example - JSON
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