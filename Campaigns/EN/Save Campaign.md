# About
* Modify and save campaign data

# Class
celmarket\Campaigns\CampaignsEdit

# Method
saveCampaign

# API
* method: campaign
* action: saveCampaign
 
# Parameters
* numecampanie = campaign name
* CampaignData = campaign's data -> array
  * numecampanie = new campaign name
  * datastart = start date
  * dataend = end date
  * reducere = discount value
  * tip_campanie = campaign type
    * 1 = promotion
    * 2 = clearing

# Response
An object with the following attributes
* status
  * ok = successfully modified campaign data

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/2.saveCampaign.php](https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/2.saveCampaign.php)

# Example - JSON
```JSON
{
  "request": {
   "name": "X",
   "datastart": "2018-01-01",
   "dataend": "2018-01-01",
   "reducere": 1
   
  },
  
  "response": {
    "status": "ok"
  }
}
```