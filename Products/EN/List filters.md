# About
* List available filters after correlation

# Class
celmarket\Products\ProductsList

# Method
listFilters

# API
* method: products
* action: listFilters
 
# Parameters
* filters = applied filters -> JSON type object
  * keyword = search products by name
  * manufacturer = array containing manufacturer names -> array
    * (array element) = name of a manufacturer
  * status = array containing statuses -> array
    * (array element) = status (the only possible values are 0 and 1)
  * categories_id = array containing the IDs of categories -> array
    * (array element) = categoriy's ID

# Response
An object with the following attributes
* categories = array with available categories -> array
  * (array element) = category -> object
    * cid = category's ID
    * name = category's name
    * count = number of products corresponding to the current category after filters have been applied
* manufacturers = array with available manufacturers -> array
  * (array element) = manufacturer -> object
    * mid = manufacturer's ID
    * name = manufacturer's name
    * count = number of products corresponding to the current manufacturer after filters have been applied
* status = array with available statuses -> array
  * (array element) = status -> object
    * sid = status' ID - avaiable statuses: 0 and 1
    * count = number of products corresponding to the current status after filters have been applied
* promo = array with available promotions -> array
  * (array element) = promotional product
  
# Example - PHP
[https://github.com/celdotro/marketplace_examples/blob/master/Products/10.listFilters.php](https://github.com/celdotro/marketplace_examples/blob/master/Products/10.listFilters.php)

# Example - JSON
```JSON
{
  "request": {
   "filters": [
    {
      "keyword": "X",
      "manufacturer": [
        "X"
      ],
      "status": [
        1
      ],
      "categories_id": [
        "X"
      ]
    }
   ] 
  },
  
  "response": {
    "categories": [
      {
        "cid": 1,
        "name": "X",
        "count": 1
      }
    ],
    "manufacturers": [
      { 
        "mid": 1,
        "name": "X",
        "count": 1
      }
    ],
    "status": [
      {
        "sid": 0,
        "count": 0
      }
    ],
    "promo": [  ]
  }
}
```