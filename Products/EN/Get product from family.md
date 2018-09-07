# About
* Get product's data for the products that belong to a family

# Class
celmarket\Products\ProductsList

# Method
getProductsForFamily

# Parameters
* id = family's ID

# Response
An object with the following attributes
* (object attribute) = product
  * (attribute's name) = record number
  * (attribute's value) = product's data -> object
    * products_id = product's ID
    * products_name = product's name
    * url = product's link
    * products_model = product's model
    * products_image = product's image

# Example - PHP

# Example - JSON
```JSON
{
  "request": {
    "id" : 1
  },
  
  "response": {
    "0": {
      "products_id": 1,
      "products_name": "X",
      "url": "X",
      "products_model": "X",
      "products_image": "X"
    }
  }
}
``````