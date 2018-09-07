# About
* Get the data of a service request

# Class
celmarket\Email\EmailCommunication

# Method
getServiceRequest

# Parameters
* id = request's ID

# Response
An object with the following attributes
* request = request's data -> object 
  * id_prod_com = ordered product's ID
  * nume = client's name
  * telefon = client's phone number
  * nrfactura = invoice number
  * data = request's date
  * obs = return requests observations
  * motiv = selected reason of the request
    * 0 => no reason was requested
  * prorducts_model = product's model
  * products_name = product's name
  * products_url = product's link
  * raspuns = answer
  * nrcomanda = order's number
  * iban = client's IBAN code
  * nume_titular = account holder's name
* nr_fact = invoice number
* chat = conversations -> array
  * (array element) = conversation message -> object
    * raspuns = message
    * datar = send date
    * tip_discutie = conversation party
      * 0 => client
      * 1 => affiliate
      
# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Email/21.getServiceRequest.php](https://github.com/celdotro/marketplace_examples/blob/master/Email/21.getServiceRequest.php)

# Example - JSON
```JSON
{
  "request": {
    "uniqueID": 1
  },
  
  "response": {
   "request": {
    "id_prod_com": 1,
    "nume": "X",
    "telefon": "X",
    "nrfactura": 1,
    "data": "2018-01-01 00:00:00",
    "obs": "X",
    "motiv": "X",
    "products_model": "X",
    "products_name": "X",
    "products_url": "X",
    "raspuns": "X",
    "nrcomanda": 1,
    "iban": "X",
    "nume_titular": "X"
   },
   "nr_fact": 1,
   "chat": [
    {
      "raspuns": "X",
      "datar": "2018-01-01 00:00:00",
      "tip_discutie": 0
    }
   ]
  }
}
```