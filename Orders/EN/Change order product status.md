# About
* Changes the status of a product from a specific order

# Class
celmarket\Orders\OrdersUpdate

# Method
changeOrderProductStatus

# Parameters
* orders_products_id = ID of the order's product
* status = new status
    * 0 = not verified
    * 4 = missing from stock
    * 5 = ready for delviery

# Response
An object with the following attributes
* status = 1 -> operation successfully executed

# Example
> [https://github.com/celdotro/marketplace_examples/blob/master/Orders/20.changeOrderProductStatus.php](https://github.com/celdotro/marketplace_examples/blob/master/Orders/20.changeOrderProductStatus.php)