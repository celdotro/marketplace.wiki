# About
Retrieves a list of general account information

# Class
celmarket\Admin\AdminAccount

# Method
getAccountInformation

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

# Example
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/9.getAccountInformation.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/9.getAccountInformation.php)