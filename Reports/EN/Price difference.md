# About
* Price difference for external sites

# Class
celmarket\Reports\FinancialReports

# Method
priceDiff

# API
* method: reports
* action: priceDiff

# Parameters
* (none)

# Response
An object with the following attributes
* products = products -> array
  * (array element) = product
    * products_model = product's model
    * pretf = CEL price
    * eprice_min = minimum external price
    * celurl = CEL link
    * products_id = product's ID
    * categories_name = category's name
* categories = categories -> array
  * (array element) = category
    * id = category's ID
    * name = category's name
    
# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Reports/2.priceDifference.php](https://github.com/celdotro/marketplace_examples/blob/master/Reports/2.priceDifference.php)

# Example - JSON
```JSON
{
  "request": {
  },
  
  "response": {
    "products": [
      {
        "products_model": "X",
        "pretf": 1,
        "eprice_min": 1,
        "celurl": "X",
        "products_id": "X",
        "categories_name": "X"
      }
    ] 
  }
}
```