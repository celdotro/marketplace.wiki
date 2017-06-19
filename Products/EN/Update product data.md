# About
* Updates a product's data

# Class
celmarket\Products\ProductsUpdate

# Method
saveProducts

# Parameters
* array with products as sub-array -> array
  * (array element) = product -> array
    * model = product's model
    * pretf = supplier's price
    * pretlei = RON price
    * moneda = currency's id
    * status = product's status
    * pretspecial = special price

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