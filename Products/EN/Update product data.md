# About
* Updates a product's data
* Can't update pretf and pretlei in the same time
* The database must contain the tuple (pretspecial, start, end), therefore if a field is specified, the rest, that aren't yet stored in the database, are mandatory

# Class
celmarket\Products\ProductsUpdate

# Method
saveProducts

# Parameters
*Fields written in bold are mandatory*  
* array with products as sub-array -> array
  * (array element) = product -> array
    * **model** = product's model
    * pretf = supplier's price (only if pretlei wasn't supplied)
    * pretlei = RON price (only if pretf wasn't supplied)
    * moneda = currency's name
      * USD = USA Dollar
      * EUR = Euro
      * RON = Romanian Leu
      * lei = Romanian Leu
    * status = product's status
    * pret_vechi = old price
    * pretspecial = special price (must be greater than 0)
    * start = start date for special price (must be smaller than end)
    * end = end date for special price (must be greater than start)

# Response
An object with the following attributes
* updated = updated products -> array
  * (array element) = product's model
* notUpdated = products that haven't been modified -> array
  * (array element) = product's model
* exceptions = products that threw Exceptions -> array
  * (array element) = product's model
* error = products that were not used in a query -> array
  * (array element) = product's model

# Example
> [https://github.com/celdotro/marketplace_examples/blob/master/Products/7.UpdateData.php](https://github.com/celdotro/marketplace_examples/blob/master/Products/7.UpdateData.php)