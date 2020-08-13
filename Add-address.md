# About
* Adds a new address

# Class
celmarket\Admin\AdminAddresses

# Method
addAddress

# API
* method: admininfo
* action: saveAffiliateAddress
 
# Parameters
* params = address data -> array
    * type = address type
        * hq = headquarters
        * pickup = pickup address
        * return = return address
    * county = county name
    * city = city name
    * address = full address
    * zipcode = zipcode (optional)
    * status = address status
        * true = active
        * false = inactive

# Response
An object with the following attributes
* success = TRUE or FALSE
* added = TRUE

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/4.addAddress.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/4.addAddress.php)

# Example - JSON
```JSON
{
    "request": {
        "type": "pickup",
        "county": "Sector 6",
        "city": "Bucuresti",
        "address": "Strada Test, nr. 1",
        "zip": 123456,
        "status": true
    },
  
    "response": {
        "success": true,
        "added": true
    }
}
```