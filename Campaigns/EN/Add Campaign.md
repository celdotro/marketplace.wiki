# About
* In order to add a new campaign, its name, start date and end date have to be specified
* The starting date has to be smaller or equal to the end date
* **Attention!** The starting date can be smaller than the current date

# Class
celmarket\Campaigns\CampaignsCreate

# Method
newCampaign

# API
* method: campaign
* action: newCampaign

# Parameters
* numecampanie = campaign name
* datastart = start date
* dataend = end date
* type = campaign type
  * 1 = promotion
  * 2 = clearing

# Response
An object with the following attributes
* status
  * ok = successfully added a new campaign

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/1.newCampaign.php](https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/1.newCampaign.php)

# Example - JSON
```JSON
{
  "request": {
    "name": "X",
    "dateStart": "2018-01-01",
    "dateEnd": "2018-01-01"
  },

  "response": {
    "success": 1
  }
}
```