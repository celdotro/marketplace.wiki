# About
List all products that can be billed

# Class
celmarket\Admin\AdminReports

# Method
getBillableProducts

# API
* method: admininfo
* action: getBillableProducts
 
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

# Example - PHP
> [https://githb.com/celdotro/marketplace_examples/blob/master/Admin/10.getBillableProducts.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/10.getBillableProducts.php)

# Example - JSON
```JSON
{
  "request": {
    
  },
  
  "response": {
    [
      {
        "products_model": "X",
        "pv": 1,
        "pi": 1,
        "cantitate": 1,
        "categorie": 1
      }
    ] 
  }
}
```