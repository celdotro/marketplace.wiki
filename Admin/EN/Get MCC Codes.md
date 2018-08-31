# About
* Get all MCC Codes 
* MCC = Merchant Category Code
* All translation to Romanian were made with Google Translate

# Class
celmarket\Admin\AdminInformation

# Method
getMccCodes

# API
* method: admininfo
* action: getMccCodes
 
# Parameters
* filters = array with necessary filters -> array
  * mcc = whole or part of MCC
  * descriere = whole or part of MCC's description
  * descriere_romana = whole or part of MCC's description in Romanian

# Response
An object with the following attributes
* mcc = found MCC's -> array
  * (array element) = MCC
    * mcc = MCC
    * tcc = TCC
    * descriere_categorie = category description
    * tip_flux_preaprobare = pre-approval flux type
    * detalii = details
    * descriere_categorie_romana = category description in Romanian
    * detalii_romana = details in Romanian

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/26.getMccCodes.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/26.getMccCodes.php)

# Example - JSON
```JSON
{
  "request": {
   "filters": {
    "mcc": "X",
    "descriere": "X",
    "descriere_romana": "X"
   } 
  },
  
  "response": {
    "mcc": [
      {
        "mcc": "X",
        "tcc": "X",
        "descriere_categorie": "X",
        "tip_flux_preaprobare": "X",
        "detalii": "X",
        "descirere_categorie_romana": "X",
        "detalii_romana": "X"
      }
    ]
  }
}
```