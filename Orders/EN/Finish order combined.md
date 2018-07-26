# About
Finishes an order by automatically taking all the necessary steps

# Class
celmarket\Orders\OrdersData

# Method
finishOrderCombined

# Parameters
* orders_id = order's ID
* serie = invoice series
* nr_fact = invoice number
* awb = AWB number
* idAdresaRidicare = pick up address ID
* observations = observations
* products = products -> array
  * (arraty element) = product -> array
    * (sub-array element) = product's data
        * products_price = product's price
        * cantitate = product's quantity
        * tva = product's VAT
        * id_prod_com = product's order ID
        * deschidere_colet = package opening
        * status_livrare = delivery status
          * 0 = unverified
          * 4 = out of stock
          * 5 = ready for delivery

# Response
An object with the following attributes
* success = 1 => operation was successfully executed 

# Example
> [https://github.com/celdotro/marketplace_examples/blob/master/Orders/29.finishOrderCombined.php](https://github.com/celdotro/marketplace_examples/blob/master/Orders/29.finishOrderCombined.php)