# About
* Updates an orders' products data
* If an invoice was generated, the only data that can be modified is the delivery status
* Transportation and package opening taxes will be ignored (can't be modified)

# Class
celmarket\Orders\OrdersUpdate

# Method
updateProductsFromOrder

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
The message: 'S-a actualizat 1 produs' for 1 updated product or 'S-au actualizat X produse', where X represents the number of updated products

# Example
> [https://github.com/celdotro/marketplace_examples/blob/master/Orders/4.updateProductsFromOrder.php](https://github.com/celdotro/marketplace_examples/blob/master/Orders/4.updateProductsFromOrder.php)