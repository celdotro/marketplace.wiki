# About
* Set order's data necessary for AWBs
* It's necessary to specify the number of packages and kg or if the order will be delivered by envelope

# Class
celmarket\Orders\OrdersAWBInfo

# Method
setAwbInfo

# API
* method: orders
* action:  setAwbInfo
 
# Parameters
* cmd = order's id
* courier = courier's name
* idAdresaRidicare = pick-up address' ID
* plic = if the order is delivered by envelope
  * 0 / null / missing = the order is not delivered by envelope
  * 1 = delivered by envelope
* packages = number of packages
* kg = weight in kilograms
* sambata = whether the package can be delivered on a Saturday

# Response
An object with the following attributes
* success = 1 -> if the modifications were successfully made

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/Orders/6.setAwbInfo.php](https://github.com/celdotro/marketplace_examples/blob/master/Orders/6.setAwbInfo.php)

# Example - JSON
```JSON
{
  "request": {
   "cmd": 1,
   "courier": "X",
   "idAdresaRidicare": 1,
   "plic": 0,
   "packages": 1,
   "kg": 1,
   "sambata": 0 
  },
  
  "response": {
    "success": 1
  }
}
```