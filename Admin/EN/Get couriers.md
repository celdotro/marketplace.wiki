# About
* Get couriers list

# Class
celmarket\Admin\AdminAccount

# Method
getCouriers

# API
* method: admininfo
* action: getCouriers
 
# Parameters
* (none)

# Response
An object with the following attributes
* (courier) -> object
  * id = courier's ID
  * label = courier's name

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/23.getCouriersList.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/23.getCouriersList.php)

# Example - JSON
```JSON
{
  "request": {
    
  },
  
  "response": {
   "0": {
    "id": 1,
    "label": "X"
   } 
  }
}
```