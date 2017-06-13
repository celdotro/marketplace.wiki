# About
* An AWB can be created only for existing orders, therefore it is necessary for the order ID to be passed to the creation method.
* An AWB can be created only for a courier, therefore delivery to the headquaters (rom.: livrarea la sediu) is not a valid option for the creation method.

# Class
celmarket\AWB\AWBImport

# Method
setAwb

# Parameters
* cmd = order's ID

# Response
An object with the following attributes
* success
  * 1 = success

# Example
> [https://github.com/celdotro/marketplace_examples/blob/master/AWB/1.setAwb.php](https://github.com/celdotro/marketplace_examples/blob/master/AWB/1.setAwb.php)