# About
* Allows a product to be added to a campaign with a custom promotional price that doesn't keep into account the campaign's discount

# Class
celmarket\Campaigns\CampaignsEdit

# Method
saveProduct

# Parameters
* numecampanie = campaign's name
* model = product's model
* promo = promotional price
* start = starting date
* end = end date

# Response
An object with the following attributes
* message = Produsul a fost adaugat -> successfully added, Produsul nu a fost adaugat -> failed to add the product

# Example
> [https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/5.saveProduct.php](https://github.com/celdotro/marketplace_examples/blob/master/Campaigns/5.saveProduct.php)