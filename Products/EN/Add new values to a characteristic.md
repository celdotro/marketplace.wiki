# About
* Add new values to a characteristic's list

# Class
celmarket\Products\ProductsInsert

# Method
addValuesToCharacteristic

# API
* method: products
* action: addValuesToCharacteristic
 
# Parameters
* categID = category's ID
* charactID = characteristic's ID
* charactValues = characteristic's values -> array
  * (array element) = a new value for the characteristic

# Response
An object with the following attributes
* success = 1 -> successfully added
  
# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Products/9.addValuesToCharacteristic.php](https://github.com/celdotro/marketplace_examples/blob/master/Products/9.addValuesToCharacteristic.php)

# Example - JSON
```JSON
{
  "request": {
   "categID": 1,
   "charactID": 1,
   "charactValues": [
    "X"
   ] 
  },
  
  "response": {
    "success": 1
  }
}
```