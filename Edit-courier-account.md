# About
* Edit courier account

# Class
celmarket\Admin\AdminCouriers

# Method
editAccount

# API
* method: admininfo
* action: addAccountCourier
 
# Parameters
* id = courier account ID
* params = courier account data -> array
    * courier_id = courier ID
    * name = courier account name
    * awb_format = AWB format
    * client_id = client ID
    * username = courier account username
    * password = courier account password
    * service = courier service
    * epod = ePOD
        * 1 = enable ePOD
        * 0 = disable ePOD

# Response
An object with the following attributes
* success = TRUE or FALSE
* error = error if success is FALSE
    * client_id = client ID is not valid
    * username = username is not valid
    * password = password is not valid

# Example - PHP
<!-- > [https://github.com/celdotro/marketplace_examples/blob/master/Admin/4.addAddress.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/4.addAddress.php) -->

# Example - JSON
```JSON
{
    "request": {
        "id": 1234,
        "courier_id": 2,
        "name": "Urgent Cargus - TEST",
        "awb_format": "A4",
        "username": "test",
        "password": "123456"
    },
  
    "response": {
        "success": true
    }
}
```