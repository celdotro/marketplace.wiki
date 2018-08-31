# About
* Lists all pick-up points addresses

# Class
celmarket\Admin\AdminAddress

# Method
listAddresses

# API
* method: admininfo
* action: listAddresses
 
# Parameters
(No parameters)

# Response
An array with the following elements
* (array element) = a pick-up address -> object
  * id = address' ID
  * address = value of address
  * data_adaugarii = add date
  * data modificarii = last update's date
  * id_curier = courier's ID
  * fan_clid = FAN Courier's client ID
  * fan_pass = FAN Courier's password
  * c_user = courier's user
  * nemo_api_key = API key from NemoExpress's account
  * curierData = concatenated courier's data
  * curier = courier

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/6.listAddresses.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/6.listAddresses.php)

# Example - JSON
```JSON
{
  "request": {
    
  },
  
  "response": {
    [
      {
        "id": 1,
        "adresa": "x",
        "data_adaugarii": "01-01-2018",
        "data_modificarii": "01-01-2018",
        "id_curier": 0,
        "fan_clid": "",
        "fan_pass": "",
        "c_user": "",
        "nemo_api_key": "",
        "curierData": "",
        "curier": ""
      }
    ]
  }
}
```