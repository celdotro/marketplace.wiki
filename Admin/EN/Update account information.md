# About
Updates the following data of an affiliate: CIF, IBAN, phone number, password, bank's name, full name, headquarter's address, and short description

# Class
celmarket\Admin\AdminAccount

# Method
updateAccountInformation

# Parameters
(at least 1 parameter is mandatory)
* cif = fiscal identification code / unique identification number
* iban = International Bank Account Number (IBAN)
* phone number = affiliate's phone number
* password = affiliate's password
* bank = bank's name (if the bank is found in the default bank list, then the name will be extracted automatically from the IBAN)
* fullName = company's full name (include SC, SA, SRL etc.)
* description = short description
* apiLink = api callback
  * link **must** have 3 parameters:
    1. alert_type
    2. alert_value
    3. other_parameters
  * value placeholder will be written as $1$ for the first parameter, $2$ for the second, and $3$ for the third
  * example: **http://example.com/api.php?alert_type=$1$&alert_value=$2$&other_parameters=$3$**

# Response
An object with the following attributes
* success = 1 => the operation was successful

# Example
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/8.updateAccountInformation.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/8.updateAccountInformation.php)