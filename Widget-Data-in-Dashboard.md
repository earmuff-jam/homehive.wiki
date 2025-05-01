## Purpose

The main purpose of this wiki is to determine the data that needs to be displayed in the three widgets in Invoicer [Pro Features] Dashboard. The conclusion of this wiki should determine the best data to display in the three widgets. 

### Request Parameters

The request parameters that are used to build the spike is - 

``` json

PDF DETAILS - 
{"title":"Rent for the month of March","caption":"Test title","note":"No additional notes","start_date":"04-15-2025","end_date":"04-30-2025","tax_rate":"1","invoice_header":"test","items":[{"descpription":"test","caption":"test","quantity":"1","price":"1","payment":"1","payment_method":"zelle"}],"updated_on":"2025-04-15T13:14:09.627Z"}

SENDER -
{"first_name":"test","last_name":"test","email_address":"test@gmail.com","phone_number":"1231231231","street_address":"112","city":"1","state":"1","zipcode":"11231","updated_on":"2025-01-06T01:40:29.469Z"}


RECIEVER -
{"first_name":"test","last_name":"test","email_address":"test@gmail.com","phone_number":"1231231231","street_address":"112","city":"1","state":"1","zipcode":"11231","updated_on":"2025-01-06T01:40:17.479Z"}

```




