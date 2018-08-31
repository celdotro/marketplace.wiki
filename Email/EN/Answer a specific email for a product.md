# About
Answer a specific email for a product

# Class
EmailCommunication

# Method
answerProductEmail

# API
* method: email
* action: answerProductEmail
 
# Parameters
* questionID = the ID of the question to be answered
* answer = the answer

# Response
An object with the following attributes
* success = 1 - successfully answered

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Email/7.answerProductEmail.php](https://github.com/celdotro/marketplace_examples/blob/master/Email/7.answerProductEmail.php)

# Example - JSON
```JSON
{
  "request": {
   "questionID": 1,
   "answer": "X" 
  },
  
  "response": {
    "success": 1
  }
}
```