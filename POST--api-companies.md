payload
```
{
   "name":"Company Name 1", 
   "street_address":"Krumtappen", 
   "house_no":"2",
   "phone_no": "+4598726543", 
   "city":"Copenhagen",
   "country":"Denmark", 
   "status":true, 
   "vat_no": "1234433"
}
```
Response: on success 201
```
{
    "message": "Company created successfully",
    "data": {
        "name": "Company Name 1",
        "street_address": "Krumtappen",
        "house_no": "2",
        "phone_no": "+4598726543",
        "city": "Copenhagen",
        "country": "Denmark",
        "status": true,
        "vat_no": "1234433",
        "id": 3
    }
}
```