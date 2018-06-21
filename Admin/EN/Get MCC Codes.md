# About
* Get all MCC Codes 
* MCC = Merchant Category Code

# Class
celmarket\Admin\AdminInformation

# Method
getMccCodes

# Parameters
* filters = array with necessary filters -> array
  * mcc = whole or part of MCC
  * descriere = whole or part of MCC's description

# Response
An object with the following attributes
* mcc = found MCC's -> array
  * (array element) = MCC
    * mcc = MCC
    * tcc = TCC
    * descriere_categorie = category description
    * tip_flux_preaprobare = pre-approval flux type
    * detalii = details

# Example
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/26.getMccCodes.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/26.getMccCodes.php)