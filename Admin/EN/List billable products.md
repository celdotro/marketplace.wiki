# About
List all products that can be billed

# Class
celmarket\Admin\AdminReports

# Method
getBillableProducts

# Parameters
(none)

# Response
An object with the following attributes
* (attribute) = product that can be billed -> array
  * products_model = product's model
  * pv = sales price (without VAT)
  * pi = entry price
  * cantitate = quantity
  * categorie = category's name

# Example
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/10.getBillableProducts.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/10.getBillableProducts.php)