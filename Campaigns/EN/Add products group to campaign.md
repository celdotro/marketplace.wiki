# About
* Adds a group of products to a campaign

# Class
celmarket\Campaigns\CampaignsEdit

# Method
addAllUsingFilters

# API
* method: campaign
* action: addAllUsingFilters

# Parameters
* name = product's name
* manufacturer = manufacturer's name
* categories = category's name
* idcampanie = campaign's ID
* numecampanie = campaign's name

# Response
An object with the following attributes
* success = 1 -> the operation was successfully executed

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/16.addAllUsingFilters.php](https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/16.addAllUsingFilters.php)

# Example - JSON
```JSON
{
  "request": {
    "name": "X",
    "manufacturer": "X",
    "categories": "X",
    "idcampanie": 1,
    "numecampanie": "X"
  },
  
  "response": {
    "success": 1
  }
}
```