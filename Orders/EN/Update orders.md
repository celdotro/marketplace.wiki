# About
* Updates an orders' products data
* If an invoice was generated, the only data that can be modified is the delivery status
* Transportation and package opening taxes will be ignored (can't be modified)

# Class
celmarket\Orders\OrdersUpdate

# Method
updateProductsFromOrder

# API
* method: orders
* action:  updateProductsFromOrder
 
# Parameters
* order = order's id
* data = products' data -> array
  * (array element) = product's data -> array
    * products_price = product's price
    * cantitate = product's quantity
    * tva = VAT value as a percent
    * id_prod_com = product's order id (unique for all orders)
    * deschidere_colet = open package option
      * 0 = don't open package
      * 1 = open package
    * status_livrare = delivery status
      * 0 = unverified
      * 4 = out of stock
      * 5 = prepared for delivery

# Response
An object with the following attributes
* numUpdated = number of updated products

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Orders/4.updateProductsFromOrder.php](https://github.com/celdotro/marketplace_examples/blob/master/Orders/4.updateProductsFromOrder.php)

# Example - JSON
```JSON
{
  "request": {
    "order": 1,
    "data": [
      {
        "products_price": 1,
        "cantitate": 1,
        "tva": 1,
        "id_prod_com": 1,
        "deschidere_colet": 0,
        "status_livrare": 0
      }
    ]
  },
  
  "response": {
    "numUpdated": 0
  }
}
```