# About
* Update price, old price, stock, status, delivery time without the need for validation

# Class
celmarket\Products\ProductsUpdate

# Method
updateStockAndPrice

# API
* method: products
* action: updateStockAndPrice
 
# Params
*Fields with bold are required*  
**The maximum number of products that can be send in a request is 5000.**

* products = array that contains a subarray with products-> array
  * (element from array) = product -> array
    * **products_model** = Product's model
    * **vendor_ext_id** = unique identification id  (for products that have duplicate models)
    * pretf = price without VAT
    * status = Product's status
    * pret_vechi = Old prive
    * procesare_in = Delivery time (expressed in days)
    * stoc = Product's stock

# Response
An object with the following props
* updated = updated products -> number
* bad_list = failed products -> array
  * (element from array) = product's model

# Example - PHP


# Example - JSON
```JSON
{
  "request": {
   "products": [
    {
      "products_model": "X",
      "vendor_ext_id": 1231231,
      "pretf": 1,
      "status": 1,
      "pret_vechi": 1,
      "procesare_in": 1,
      "stoc": 1
    },
    {
      "products_model": "X",
      "vendor_ext_id": 4412212,
      "pretf": 1,
      "status": 1,
      "pret_vechi": 1,
      "procesare_in": 1,
      "stoc": 1
    }
    ]
  },
  
  "response": {
    "updated": [
      "X"
    ],
    "bad_list": [
      {
        "column": "X",
        "msg": "X"
      }
    ]
  }
}
```