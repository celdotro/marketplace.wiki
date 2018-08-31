# About
* An AWB can be used for one order

# Class
celmarket\AWB\AWBImport

# Method
importAwb

# API
* method: orders
* action: importAwb
 
# Parameters
* cmd = order's ID
* awb = AWB's number
* idAdresaRidicare = pickup address' ID (optional - in case this isn't specified, the default ID will be used)

# Response
An object with the following attributes
* success = 1 => operation successfully executed

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/AWB/1.importAWB.php](https://github.com/celdotro/marketplace_examples/blob/master/AWB/1.importAWB.php)

# Example - JSON
```JSON
{
  "request": {
   "cmd": 1,
   "awb": 1,
   "idAdresaRidicare": 1 
  },
  
  "response": {
    "success": 1
  }
}
```