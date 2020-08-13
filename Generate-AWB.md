# About
* Generate AWB
* If awbReceiver parameter is not sent, then the recipient is taken from order

# Class
celmarket\Orders\OrdersAWB

# Method
generateAwb

# API
* method: orders
* action: generateAwb

# Parameters
* awbData = AWB data -> array
    * orders_id = order's ID
    * courier_account = courier account ID
    * envelopes = envelopes number
    * packages = packages number
    * weight = total weight
    * repayment = refund amount
    * insurance = assured amount
    * awb_format = AWB format
    * service = courier service
    * comments = AWB observations
* awbSender = sender's data -> array
    * address_id = address ID
    * contact_id = contact person ID
* awbReceiver = recipient data (optional) -> array
    * company = recipient is a company
        * true = recipient is a company
        * false = recipient is not a company
    * name = company name
    * contact = contact person name
    * phone = phone number
    * county = county in string format
    * city = city in string format
    * address = full address
* awbOptions = AWB options (optional) -> array
    * open_package = option to open package on delivery
        * true = open on delivery
        * false = no open on delivery
    * saturday_delivery = saturday delivery option
        * true = saturday delivery
        * false = no saturday delivery
    * epod = ePOD option
        * true = ePOD is used
        * false = ePOD is not used

# Response
An object with the following attributes
* success = 1 or 0
* awb_id = new AWB ID
* awb_number = new AWB number

# Example - PHP
> [https://github.com/celdotro/marketplace_examples/blob/master/AWB/5.generateAwb.php](https://github.com/celdotro/marketplace_examples/blob/master/AWB/5.generateAwb.php)

# Example - JSON
```JSON
{
    "request": {
        "orders_id": 123,
        "courier_account": 123,
        "sender": {
            "address_id": 123,
            "contact_id": 123
        },
        "receiver": {
            "company": true,
            "name": "SC TEST SRL",
            "contact": "Ion Popescu",
            "phone": 0724123456,
            "county": "Sector 6",
            "city": "Bucuresti",
            "address": "Bld. Iuliu Maniu, nr. X"
        },
        "envelopes": 0,
        "packages": 1,
        "weight": 1,
        "repayment": 0,
        "insurance": 0,
        "awb_format": "A4",
        "comments": "TEST",
        "options": {
            "open_package": true,
            "saturday_delivery": false,
            "epod": false
        }
    },

    "response": {
        "success": 1,
        "awb_id": "e59b2779414e8a2ab9f9c753cb33ef39",
        "awb_number": 123456789
    }
}
```