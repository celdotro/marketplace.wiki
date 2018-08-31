# About
Bills available products
* **WARNING**: If more there is an attempt to bill more than the available quantity for any product, the operation will fail
* **WARNING**: Discounts will be billed in full

# Class
celmarket\Admin\AdminReports

# Method
billProducts

# API
* method: admininfo
* action: billProducts
 
# Parameters
* (array) = products to bill
  * (array element) = product
    * products_model = product's model
    * pv = sales price
    * pi = entry price
    * cantitate = billed quantity
    * sr = invoice's series
    * nr = invoice's number

# Response
An object with the following attributes
* success = 1 - operation was successful

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/11.billProducts.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/11.billProducts.php)

# Example - JSON
```JSON
{
  "request": {
    "0" : {
      "products_model": "X",
      "pv": 0,
      "pi": 0,
      "cantitate": 1,
      "sr": "X",
      "nr": 1
    }
  },
  
  "response": {
    "success": 1
  }
}
```