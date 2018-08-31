# About
Send an email containing a report about a bug encountered in the system

# Class
celmarket\Email\EmailContact

# Method
sendBugReport

# API
* method: email
* action: sendBugReport
 
# Parameters
* message = affiliate's message
* debug = debug information -> array (custom structure)

# Response
An object with the following attributes
* success = 1 - operation was successfully executed 

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Email/5.sendBugReport.php](https://github.com/celdotro/marketplace_examples/blob/master/Email/5.sendBugReport.php)

# Example - JSON
```JSON
{
  "request": {
    "message": "X",
    "debug": "X"
  },
  
  "response": {
    "success": 1
  }
}
```