# About
Retrieve service or return requests

# Class
AdminReports

# Method
getServiceRequests

# Parameters
* type = report type
  * 0 = service
  * 1 = return
* page = page number (groups of 50)

# Response
An object with the following attributes
* (array element) = request
  * id_unic = request's ID
  * nr = request's number
  * nume = client's name
  * nrfactura = invoice's number
  * produsul = product's name
  * cantitate = ordered quantity
  * datal = request date
  * motiv = reason
  * obs = observations
  * dorinta_client = client's wishes

# Example
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/12.getServiceRequests.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/12.getServiceRequests.php)