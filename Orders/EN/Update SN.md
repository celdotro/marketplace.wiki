# About
Updates an ordered product's SN

# Class
OrdersData

# Method
updatesn

# Parameters
* id_disp_fact = invoice disposition's number
* products = array of products -> array
  * (array element) = product
    * model = product's model
    * sn = product's SN

# Response
An object with the following attributes
* success = 1 -> operation successfully executed

# Example
> [https://github.com/celdotro/marketplace_examples/blob/master/Orders/13.getOrderStatusList.php](https://github.com/celdotro/marketplace_examples/blob/master/Orders/13.getOrderStatusList.php)