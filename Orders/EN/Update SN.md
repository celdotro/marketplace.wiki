# About
Updates an ordered product's SN

# Class
OrdersData

# Method
updatesn

# API
* method: orders
* action:  updatesn
 
# Parameters
* id_disp_fact = invoice disposition's number
* products = array of products -> array
  * (array element) = product
    * model = product's model
    * sn = product's SN

# Response
An object with the following attributes
* success = 1 -> operation successfully executed

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Orders/13.getOrderStatusList.php](https://github.com/celdotro/marketplace_examples/blob/master/Orders/13.getOrderStatusList.php)

# Example - JSON
```JSON
{
  "request": {
    "id_disp_fact": 1,
    "products": [
      {
        "model": "X",
        "sn": "X"
      }
    ]
  },
  
  "response": {
    "success": 1
  }
}
```