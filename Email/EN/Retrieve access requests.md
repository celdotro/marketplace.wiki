# About
* Retrieve category access request list

# Class
celmarket\Admin\AdminInformation

# Method
getRequests

# Parameters
* availability = request's availability
  * -1 = declined
  * 0 = unanswered
  * 1 = approved
  * 2 = any status
  
# Response
An object with the following attributes
* requests = requests list
  * category_id = category's ID
  * data = request date
  * rezolvat = status

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/33.getCategoryAccessRequests.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/33.getCategoryAccessRequests.php)

# Example - JSON
```JSON
{
  "request": {
   "availability": 1 
  },
  
  "response": {
    "requests":[
      {
        "category_id": 1,
        "data": "01-01-2018",
        "rezolvat": 1
      }
    ]
  }
}
```