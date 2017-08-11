# About
Updates the following data of an affiliate: CIF, IBAN, and phone number

# Class
celmarket\Admin\AdminAccount

# Method
updateAccountInformation

# Parameters
(at least 1 parameter is mandatory)
* cif = fiscal identification code / unique identification number
* iban = International Bank Account Number (IBAN)
* phone number = affiliate's phone number

# Response
An object with the following attributes
* success = 1 => the operation was successful

# Example
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/8.updateAccountInformation.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/8.updateAccountInformation.php)