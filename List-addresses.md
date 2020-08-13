# About
* List all addresses

# Class
celmarket\Admin\AdminAddresses

# Method
getAddresses

# API
* method: admininfo
* action: getAffiliateAddresses
 
# Parameters
(No parameters)

# Response
An array with the following elements
* (element din  array) = an address -> obiect
    * id = address ID
    * type = address type
        * hq = headquarters
        * pickup = pickup address
        * return = return address
    * county = county name
    * city = city name
    * address = full address
    * zip = zipcode
    * favorite = favorite address
        * 1 = address is favorite
        * 0 = address is not favorite
    * status = address status
        * 1 = address is active
        * 0 = address is inactive
    * added = added date (Y-m-d H:i:s)

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/6.listAddresses.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/6.listAddresses.php)

# Example - JSON
```JSON
{
    "request": {},

    "response": [
        {
            "id": 1,
            "type": "pickup",
            "county": "Sector 1",
            "city": "Bucuresti",
            "address": "Strada Test, nr. 1",
            "zip": 123456,
            "favorite": 0,
            "status": 1,
            "added": "2020-07-17 16:45:02",
        }
    ]
}
```