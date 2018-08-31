# About
* Give an answer to an order's question

# Class
celmarket\Email\EmailCommunication

# Method
answerOrderContact

# API
* method: email
* action: answerOrderContact
 
# Parameters
* id = order's ID
* answer = answer

# Response
An object with the following attributes
* success = 1 -> operation was successfully executed

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Email/18.answerOrderContact.php](https://github.com/celdotro/marketplace_examples/blob/master/Email/18.answerOrderContact.php)

# Example - JSON
```JSON
{
  "request": {
   "id": 1,
   "answer": "X" 
  },
  
  "response": {
    "success": 1
  }
}
```