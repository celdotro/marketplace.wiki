# About
* Retrieve a summary of account information

# Class
celmarket\Admin\AdminInformation

# Method
getInformationCombined

# API
* method: admininfo
* action: getInformationCombined
 
# Parameters
* filters = filters -> array
  * mcc = MCC code
  * descriere = a fragment from the MCC description
  * descriere_romana = a fragment from the Romanian MCC description
* start = start position

# Response
An object with the following attributes
* counties = counties -> object
  * (object's attribute) = county
* current MCC = current MCC code -> object
  * (object's attribute) = current MCC code
* mccCodes = MCC codes -> object
  * mcc = list of MCC codes -> array
    * (array element) = MCC code and it's details
      * mcc = MCC code
      * tcc = TCC specification
      * descriere_categorie = category's description
      * tip_flux_preaprobare = preapproval flux type
      * detalii = MCC code's details
      * detalii_romana = Romanian MCC code's details
      * descriere_categorie_romana = Romanian category's description
  * count = number of MCC codes
* accountInformation = account details -> object
  * IBAN = IBAN code
  * CIF = CIF code
  * telefon = telephone number
  * bankName = bank's name
  * fullName = affiliate's full name
  * hqAddress = headquarters address
  * commission_categories = commission categories -> object
    * (object's attribute) = category
      * (key) = category's ID
      * name = category's name
      * children = category's children -> array
      * commission = commission
  * api_link = API link
  * allowCreditCard = credit card usage permission
  * judet = county
  * localitate = city
  * person = person
  * description = description
  * reg = commercial registry registration number -> object
    * j1
    * j2
    * j3
    * j4

# Example - PHP

# Example - JSON
```JSON
{
  "request": {
    "filters": {
      "mcc": "X",
      "descriere": "X".
      "descriere_romana": "X"
    },
    "start": 0
  },
  
  "response": {
    "counties": [],
    "currentMCC": {
      "X": "X"
    },
    "mccCodes": {
      "mcc": [
        {
          "mcc": "X",
          "tcc": "X",
          "descriere_categorie": "X",
          "tip_flux_preaprobare": "X",
          "detalii": "X",
          "detalii_romana": "X",
          "descriere_categorie_romana": "X"
        }
      ],
      "count": 1
    },
    "accountInformation": {
      "IBAN": "X",
      "CIF": "X",
      "telefon": "X",
      "bankName": "X",
      "fullName": "X",
      "hqAddress": "X",
      "commission_categoires": {
        "1": {
          "name": "X",
          "children": [],
          "commission": 1
        }
      },
      "api_link": "X",
      "allowCreditCard": 0,
      "judet": "X",
      "localitate": "X",
      "person": "X",
      "description": "X",
      "reg": {
        "j1": "X",
        "j2": "X",
        "j3": "X",
        "j4": "X"
      }
    }
  }
}
```