# About
Retrieves a list of general account information

# Class
celmarket\Admin\AdminAccount

# Method
getAccountInformation

# API
* method: admininfo
* action: getAccountInformation
 
# Parameters
* (none)

# Response
An object with the following attributes
* IBAN = IBAN code
* CIF = CIF / CUI code
* telefon = telephone number
* bank = bank's name (if the bank is found in the default bank list, then the name will be extracted automatically from the IBAN)
* fullName = company's full name (include SC, SA, SRL etc.)
* description = short description
* commission_categories = the appliable commission for each available category
  * name = category's name
  * commission = category's commission
  * children = category's children -> array
* api_link = API link
* allowCreditCard = allow credit card
* judet = county
* localitate = city
* person = person
* description = description
* reg = commercial register number -> object
  * j1
  * j2
  * j3
  * j4
* timpProcesareImplicit = default processing time for orders

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/9.getAccountInformation.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/9.getAccountInformation.php)

# Example - JSON
```JSON
{
  "request": {
    
  },
  
  "response": {
    "IBAN": "X",
    "CIF": "X",
    "telefon": "X",
    "bank": "X",
    "fullName": "X",
    "hqAddress": "X",
    "description": "x,",
    "commission_categories":[
      {
        "name": "X",
        "commission": 1,
        "children": []
      }
    ],
    "api_link": "X",
    "allowCredtCard": 0,
    "judet": "X",
    "localitate": "X",
    "person": "X",
    "descirption": "X",
    "reg": {
      "j1": "X",
      "j2": "X",
      "j3": "X",
      "j4": "X"
    },
    "timpProcesareImplicit": "X"
  }
}
```