# About
* Set limited stock for all products in a campaign

# Class
celmarket\Campaigns\CampaignsEdit

# Method
setCampaignStoc

# API
* method: campaign
* action: setCampaignStoc

# Parameters
* id = campaign's ID
* stoc = general stock

# Response
An object with the following attributes
* success = 1 -> operation was successfully executed
``
# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/8.setCampaignStock.php](https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/8.setCampaignStock.php)

# Example - JSON
```JSON
{
  "request": {
    "id": 1,
    "stoc": 1
  },
  
  "response": {
    "success": 1
  }
}
```