# About
* Edit an address

# Class
celmarket\Admin\AdminAddresses

# Method
editAddress

# API
* method: admininfo
* action: saveAffiliateAddress
 
# Parameters
* id = address ID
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
* updated = TRUE

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/5.editAddress.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/5.editAddress.php)

# Example - JSON
```JSON
{
    "request": {
        "address_id": 1234,
        "type": "pickup",
        "county": "Sector 6",
        "city": "Bucuresti",
        "address": "Strada Test, nr. 1",
        "zip": 123456,
        "status": true
    },
  
    "response": {
        "success": true,
        "updated": true
    }
}
```