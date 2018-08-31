# About
* Get service requests for the current affiliate

# Class
celmarket\Email\EmailCommunication

# Method
getServiceRequests

# API
* method: email
* action: getServiceRequests
 
# Parameters
* minDate = minimum date
* maxDate = maximum date
* product_model = product's model
* start = start position

# Response
An object with the following attributes
* requests = clients' requests -> array
  * request -> obiect
    * id_unic = request's ID
    * id_prod_com = ordered product's ID
    * nume = client's name
    * nrfactura = invoice number
    * data = request's date
    * obs = client's observations (client's message)
    * products_model = product's model
    * products_name = product's name
    * products_url = product's URL
    * (optional) answer = affiliate's answer
* count = number of requests
* start = start position
* limit = number of listed products
* step = number of products on a page

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Email/8.getServiceRequests.php](https://github.com/celdotro/marketplace_examples/blob/master/Email/8.getServiceRequests.php)

# Example - JSON
```JSON
{
  "request": {
   "minDate": "01-01-2018",
   "maxDate": "01-01-2018",
   "product_model": "X",
   "start": 1 
  },
  
  "response": {
    "requests": [
      {
        "id_unic": 1,
        "id_prod_com": 1,
        "nume": "X",
        "nrfactura": 1,
        "data": "01-01-2018",
        "obs": "X",
        "products_model": "X",
        "products_name": "X",
        "products_url": "X",
        "raspuns": "X"
      }
    ],
    "count": 1,
    "start": 0,
    "limit": 1,
    "step": 1
  }
}
```