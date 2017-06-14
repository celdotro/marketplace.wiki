# About
* Modify and save campaign data

# Class
celmarket\Campaigns\CampaignsEdit

# Method
saveCampaign

# Parameters
* numecampanie = campaign name
* CampaignData = campaign's data -> array
  * numecampanie = new campaign name
  * datastart = start date
  * dataend = end date
  * reducere = discount value

# Response
An object with the following attributes
* status
  * ok = successfully modified campaign data

# Example
> [https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/2.saveCampaign.php](https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/2.saveCampaign.php)