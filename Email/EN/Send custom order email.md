# About
Sends the client a custom email related to an order

# Class
celmarket\Email\EmailOrder

# Method
sendOrderCustomEmail

# API
* method: email
* action: sendOrderCustomEmail
 
# Parameters
(parameters written in bold are mandatory)
* **cmd** = order's ID
* **subject** = email's subject
* **body** = email's body
* replyID = ID of the message of which the current one is a reply

# Response
An object with the following attributes
* success = 1 => the operation was successful

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Email/4.sendOrderCustomEmail.php](https://github.com/celdotro/marketplace_examples/blob/master/Email/4.sendOrderCustomEmail.php)

# Example - JSON
```JSON
{
  "request": {
    "cmd": 1,
    "subject": "X",
    "body": "X",
    "replyID": "X"
  },
  
  "response": {
    "success": 1
  }
}
```