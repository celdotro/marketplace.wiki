# About
Retrieves the transport tax

# Class
celmarket\Admin\AdminInformation

# Method
getTransportTax

# API
* method: admininfo
* action: getTransportTax
 
# Parameters
* (optional) id = category's ID

# Response
An object with the following attributes
* categ = tax for each category
* default = default tax -> array
  * id_categorie = category's ID
  * limita = limit
  * valoare = value

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/13.getTransportTax.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/13.getTransportTax.php)

# Example - JSON
```JSON
{
  "request": {
   "id": 1 
  },
  
  "response": {
    "categ": [],
    "default": {
      "id_categorie": 1,
      "limit": 1,
      "valoare": 1
    }
  }
}
```