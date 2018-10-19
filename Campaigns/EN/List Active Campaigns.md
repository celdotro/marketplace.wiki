# About
* Lists active campaigns

# Class
celmarket\Campaigns\CampaignsInfo

# Method
listActiveCampaigns

# API
* method: campaign
* action: listActiveCampaigns
 
# Parameters
* start = start position for the list
* limit = maximum number of returned values
* date_from = starting date
* date_to = end date
* search = search the campaign name

# Response
An object with the following attributes
* limit = maximum number of returned campaigns
* start = start position
* moreavailable = 1 -> there are more campaigns that haven't been returned, 0 -> there are no more campaigns to be returned
* data = campaign's data -> array
  * nume_campanie = campaign's name
  * discount = discount value percent
  * data_creare = campaign's creation date
  * data_start = campaign's starting date
  * data_end = campaign's end date
  * id_campanie = campaign's ID
  * tip_campanie = campaign type
    * 1 = promotion
    * 2 = clearing
* count = the total number of campaigns that correspond to the filter rules

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/7.listActiveCampaigns.php](https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/7.listActiveCampaigns.php)

# Example - JSON
```JSON
{
  "request": {
   "start": 0,
   "limit": 1,
   "date_from": "01-01-2018",
   "date_to": "01-01-2018",
   "search": "X"
  },
  
  "response": {
    "limit": 1,
    "start": 0,
    "moreavailable": 1,
    "data": [
      {
        "nume_campanie": "X",
        "discount": 1,
        "data_creare": "01-01-2018",
        "data_start": "01-01-2018",
        "data_end": "01-01-2018"
      }
    ],
    "count": 1 
  }
}
```