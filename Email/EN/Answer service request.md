# About
* Send an answer to a service request

# Class
celmarket\Email\EmailCommunication

# Method
answerServiceRequest

# API
* method: email
* action: answerServiceRequest
 
# Parameters
* id = answered request ID
* answer = answer to send
* images = images to send (must be opened with fopen in read mode)

# Response
An object with the following attributes
* success = 1 -> operation was successfully executed

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Email/9.answerServiceRequests.php](https://github.com/celdotro/marketplace_examples/blob/master/Email/9.answerServiceRequests.php)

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