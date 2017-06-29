# About
CEL.ro's API Wrapper uses the namespace "celmarket".  
It contains 3 main scripts: Auth.php, Config.php, and Dispatcher.php. Alongside these, there are specific scripts for each action and method grouped in different folders.

# Namespaces and classes
Main namespace: **celmarket**

## Config
Contains constants pointing to the server's IP.  
> Link: [https://github.com/celdotro/marketplace/blob/master/src/Config.php](https://github.com/celdotro/marketplace/blob/master/src/Config.php)

## Auth
A singleton for authentication with built-in token generation and regeneration methods.  
> Link: [https://github.com/celdotro/marketplace/blob/master/src/Auth.php](https://github.com/celdotro/marketplace/blob/master/src/Auth.php)

## Dispatcher
This is the main part of the API wrapper.
* getGuzzleClient = enforces the use of a single connection
* whitelistMethod = check if method is correct, otherwise don't contact the API unnecessarily
* send ($method, $action, $data) = main function that does the following
  1. Validates method, action and data, then builds URL based on method and action
  2. Authenticates user
  3. Instantiates a guzzleClient object and makes a POST request to the API server with
     1. Data received via the 3rd parameter as the request's body
     2. Token used for bearer type authorization header
  4. Processes the response in order to throw relevant exception messages or return the correctly formed response
>Link: [https://github.com/celdotro/marketplace/blob/master/src/Dispatcher.php](https://github.com/celdotro/marketplace/blob/master/src/Dispatcher.php)

## Action and method namespaces
Actions are sub-namespaces and folders in the project's structure that contain multiple files, each one describing a class that groups relevant methods.    

### Actions
1. AWB
2. Campaigns
3. Invoices
4. Orders
5. Pages
6. Products

### Methods
Usually methods contain:
  * data sanity check
  * API's action and method names
  * data array setting and sometimes processing
  * dispatcher call
  * result returning statement
 
For more information regarding a method, check the accompanying comments for each method.