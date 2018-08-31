# About
* Adds a product to a campaign

# Class
celmarket\Campaigns\CampaignsEdit

# Method
addProduct

# API
* method: campaign
* action: addProduct
 
# Parameters
* numecampanie = campaign's name
* model = product's model

# Response
An object with the following attributes
* message = Produsul a fost adaugat -> successfully added, Produsul nu a fost adaugat -> failed to add the product

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/4.addProduct.php](https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/4.addProduct.php)

# Example - JSON
```JSON
{
  "request": {
   "numecampanie": "X",
   "model": "X" 
  },
  
  "response": {
    "message": "Produsul a fost adaugat"
  }
}
```