# About
* Get order's questions

# Class
celmarket\Email\EmailCommunication

# Method
getOrderContact

# Parameters
* orders_id = order's ID

# Response
An object with the following attributes
* (atrtibute) = question thread -> array
  * (array element) = question/answer
      * for type = 0 - question
          * id = answer's ID
          * client = client's name
          * message = client's message
          * date = message's date
          * type = message's type
      * for type = 1
          * message = affiliate's message
          * data = message's date
          * type = message's type

# Example