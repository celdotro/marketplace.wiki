# About
* Reject order

# Class
celmarket\Payments\PaymentsReports

# Method
rejectOrder

# API
* method: Commission
* action: rejectOrder

# Parameters
* oid = order's ID
* borderou = summary's ID
* reason = order's reason

# Response
An object with the following attributes

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Payments/7.rejectOrder.php](https://github.com/celdotro/marketplace_examples/blob/master/Payments/7.rejectOrder.php)

# Example - JSON
```JSON
{
  "request": {
    "oid": 1,
    "borderou": 1,
    "reason": "X"
  },
  
  "response": {
  }
}
```