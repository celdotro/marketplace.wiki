# About
* Send AWB removal notification

# Class
celmarket\Email\EmailOrder

# Method
notifyAWBRemoval

# API
* method: email
* action: notifyAWBRemoval
 
# Parameters
* orders_id = order's ID
* reason = removal reason

# Response
An object with the following attributes
* success = 1 -> operation was succesfully executed

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Email/16.notifyAWBRemoval.php](https://github.com/celdotro/marketplace_examples/blob/master/Email/16.notifyAWBRemoval.php)

# Example - JSON
```JSON
{
  "request": {
   "orders_id": 1,
   "reason": "X" 
  },
  
  "response": {
    "success": 1
  }
}
```