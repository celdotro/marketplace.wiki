# About
* Retrieves the subscription status to API newsletter

# Class
celmarket\Admin\AdminInformation

# Method
getApiNewsletterSubscriptionStatus

# API
* method: admininfo
* action: getApiNewsletterSubscriptionStatus
 
# Parameters
* (none)

# Response
An object with the following attributes
* status = subscription status
  * 1 = subscribed
  * 0 = unsubscribed

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Admin/36.getApiNewsletterSubscriptionStatus.php](https://github.com/celdotro/marketplace_examples/blob/master/Admin/36.getApiNewsletterSubscriptionStatus.php)

# Example - JSON
```JSON
{
  "request": {
    
  },
  
  "response": {
   "status": 0
  }
}
```