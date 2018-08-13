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

# Example
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/33.getCategoryAccessRequests.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/33.getCategoryAccessRequests.php)