# About
* Removes a product from a campaign

# Class
celmarket\Campaigns\CampaignsEdit

# Method
removeProduct

# API
* method: campaign
* action: removeProduct
 
# Parameters
* numecampanie = campaign's name
* model = product's model

# Response
An object with the following attributes
* message = Produsul a fost sters -> successfully removed, Produsul nu a fost sters -> failed to remove the product

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/6.removeProduct.php](https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/6.removeProduct.php)

# Example - JSON
```JSON
{
  "request": {
   "numecampanie": "X",
   "model": "X" 
  },
  
  "response": {
    "message": "Produsul a fost sters"
  }
}
```