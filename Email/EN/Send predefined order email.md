# About
Sends the client a predefined email related to an order

# Class
celmarket\Email\EmailOrder

# Method
sendOrderEmail

# API
* method: email
* action: sendOrderEmail
 
# Parameters
* cmd = order's ID
* idEmail = ID of the predefined email

# Response
An object with the following attributes
* subject = email's subject
* body = email's body

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Email/3.sendOrderEmail.php](https://github.com/celdotro/marketplace_examples/blob/master/Email/3.sendOrderEmail.php)

# Example - JSON
```JSON
{
  "request": {
    "cmd": 1,
    "idEmail": "X"
  },
  
  "response": {
    "subject": "X",
    "body": "X"
  }
}
```