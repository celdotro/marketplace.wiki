# About
* Retrieve manufacturer's ID

# Class
celmarket\Products\ProductsList

# Method
getManufacturerID

# API
* method: products
* action: getManufacturerID
 
# Parameters
* name = manufacturer's name

# Response
An array with the following elements
* (array element) = manufacturer
  * manufacturers_id = manufacturer's ID
  * manufacturers_name = manufacturer's name

# Example - PHP

# Example - JSON
```JSON
{
  "request": {
    "name": "X"
  },
  
  "response": [
    {
      "manufacturers_id": 1,
      "manufacturers_name": "X"
    }
  ]
}
```