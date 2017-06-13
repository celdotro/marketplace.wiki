# About
* In order to add a new campaign, its name, start date and end date have to be specified
* The starting date has to be smaller or equal to the end date
* **Attention!** The starting date can be smaller than the current date

# Class
celmarket\Campaigns\CampaignsCreate

# Method
newCampaign

# Parameters
* numecampanie = campaign name
* datastart = start date
* dataend = end date

# Response
An object with the following attributes
* status
  * ok = successfully added a new campaign

# Example
> [https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/1.newCampaign.php](https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/1.newCampaign.php)