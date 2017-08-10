# About
* Returns data for products whose name fit a pattern. The list is limited by a start and limit pair of values, but also contains a field for the total number of products that fit the filter's pattern.
* No matter what limit is chosen, the maximum number of products that are returned for a call is 10.

# Class
celmarket\Products\ProductsList

# Method
listProducts

# Parameters
* start = start position
* limit = maximum number of products
* search = name based search
  * the string will be split into words and the products that contain the words in the specified order in their names will be returned
* bypassLimit = specify if the limit of maximum listed products should by bypassed (can have a negative impact on response time)
  * true = bypass limit
  * false = don't bypass limit

# Response
An object with the following attributes
* limit = total number of returned products
* start = start position of the returned list
* moreavailable = there are more products
* data = products -> array
  * pretf = supplier's price
  * products_model = product's model
  * bonus = bonus values -> array
    * (array element) = bonus
  * stoc = stock value
  * cand = add date
  * pret_vechi = former price
  * id_campanie = the id of the product's campaign
  * pret_promo = promotional price computed using the Lei price and discount
  * start = start
  * adaos = added value
  * pretlei = Lei (RON | ROL) price including VAT
  * moneda = currency's name
    * USD = USA Dollar
    * EUR = Euro
    * RON = Romanian Leu
    * lei = Romanian Leu
  * end = end
  * procesare_in = processing
  * status = status
  * products_name = product's name
  * products_url = product's url
  * garantie = duration of warranty in months for persons
  * garantie_pj = duration of warranty in months for companies
  * url = url value
  * pret_promo = product's promotional price
  * products_description = products' description
    * the description is encoded in base64
  * link = product's link
    * begins with **test.cel.ro** if a test user is being used
    * begins with **www.cel.ro** if it's in production environment
  * charact = product's characteristics -> array
    * (array element) = characteristic
      * (key) = characteristic's name
      * (value) = characteristic's values -> array
        * (array element) = a specific value of a characteristic
* count = total number of products whose names fit the filter'so pattern

# Example
> [https://github.com/celdotro/marketplace_examples/blob/master/Products/2.listProducts.php](https://github.com/celdotro/marketplace_examples/blob/master/Products/2.listProducts.php)