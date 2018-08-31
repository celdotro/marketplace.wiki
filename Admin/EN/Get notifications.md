# About
* Retrieves the notifications for the current affiliate

# Class
celmarket\Admin\AdminAccount

# Method
getNotifications

# API
* method: admininfo
* action: getNotifications
 
# Parameters
* (none)

# Response
An object with the following attributes
* notifications = current notifications (array)
  * (array element) = notification
    * id = notification's ID
    * title = notification's title
    * message = notification's message
    * date = add date
    * seen = 1, if the notification has been seen, 0 otherwise
    * href = internal link
* currentServerTime = current time on server

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/19.getNotifications.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/19.getNotifications.php)

# Example - JSON
```JSON
{
  "request": {
    
  },
  
  "response": {
    "0": {
      "id": 1,
      "title": "X",
      "message": "X",
      "date": "01-01-2018",
      "seen": 1,
      "href": "X"
    }
  }
}
```