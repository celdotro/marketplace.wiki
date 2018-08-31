# About
* Downloads an attachment belonging to an order's email and other relevant information regarding the attachment

# Class
celmarket\Email\EmailOrder

# Method
downloadOrderEmailAttachment

# API
* method: email
* action: downloadOrderEmailAttachment
 
# Parameters
* emailID = email's ID
* attachmentNumber = attachment's number

# Response
An object with the following attributes
* type = attachment's type
* filename = attached file's name
* attachment = attachment's contents encoded in base64
* mime = attachment's mime type

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Email/19.downloadOrderEmailAttachment.php](https://github.com/celdotro/marketplace_examples/blob/master/Email/19.downloadOrderEmailAttachment.php)

# Example - JSON
```JSON
{
  "request": {
   "emailID": 1,
   "attachmentNumber": 1 
  },
  
  "response": {
    "type": "X",
    "filename": "X",
    "attachment": "X",
    "mime": "X"
  }
}
```