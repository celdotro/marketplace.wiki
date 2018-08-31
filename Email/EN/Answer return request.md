# About
* Send an answer to a return request

# Class
celmarket\Email\EmailCommunication

# Method
answerReturnRequest

# API
* method: email
* action: answerReturnRequest
 
# Parameters
* id = answered request ID
* answer = answer to send
* images = images to send (must be opened with fopen in read mode)

# Response
An object with the following attributes
* success = 1 -> operation was successfully executed

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Email/11.answerReturnRequests.php](https://github.com/celdotro/marketplace_examples/blob/master/Email/11.answerReturnRequests.php)

# Example - JSON
```JSON
{
  "request": {
   "id": 1,
   "answer": "X",
   "images": "X" 
  },
  
  "response": {
    "success": 1
  }
}
```