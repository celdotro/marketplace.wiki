# About
Add another offer to an existing product

# Class
celmarket\Products\ProductsInsert

# Method
addOfferToExistingProduct

# API
* method: products
* action: addOfferToExistingProduct
 
# Parameters
* products_model = product's model
* stoc = product's stock
* pret = product's price

# Response
An object with the following attributes
* success = 1 - operation was successfully completed

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Products/13.addOfferToExistingProduct.php](https://github.com/celdotro/marketplace_examples/blob/master/Products/13.addOfferToExistingProduct.php)

# Example - JSON
```JSON
{
  "request": {
    "products_model": "",
    "stoc": 1,
    "pret": 1,
    "overridePrice": 1
  },
  
  "response": {
    "success": 1
  }
}
```