# About
* Lists commands that fit the filters

# Class
celmarket\Orders\OrdersList

# Method
listOrders

# Parameters
* start = start position for the list
* limit = maximum number of returned values
* filters = list filters -> array
  * date = date filter -> array
    * from = starting date
    * to = end date
  * customer = client's filter -> array
    * (array element) = first filter -> array
      * name = partial name
      * sign = comparison sign
        * ee = equal
        * ne = not equal
  * product = product's filter -> array
    * (array element) = first filter -> array
      * name = partial name
      * sign = comparison sign
        * ee = equal
        * ne = not equal
  * order = order's id
    * null, 0 or empty string will render the filter not applicable
  * invoice = invoice's number
    * null, 0 or empty string will render the filter not applicable
  * order_status = order's status
    * null, 0, **99** or empty string will render the filter not applicable
* stauts = (optional) if added, it will only retrieve information for the specified status, otherwise it will retrieve for all statuses

# Response
An object with the following attributes
* (attribute) = object containing information about orders with a specific status
  * (attribute's name) = status
  * (attribute's value) = an object with the following attributes
    * limit = maximum number of returned campaigns
    * start = start position
    * moreavailable = 1 -> there are more orders that haven't been returned, 0 -> there are no more orders to be returned
    * list = orders list -> array
      * (array element) = an order that fits the filter conditions -> object
        * customer_company = company / personal name of the client
        * customers_telephone = client's phone
        * data = order date
        * ora = order hour
        * mod_plata = payment method
        * status = order's status
        * valoarecomanda = order's value
        * mod_livrare = delivery method
        * orders_id = order's id
        * id_adresa_afiliat = pick-up address' ID

# Example
> [https://github.com/celdotro/marketplace_examples/blob/master/Orders/2.listOrders.php](https://github.com/celdotro/marketplace_examples/blob/master/Orders/2.listOrders.php)