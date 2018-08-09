### Create purchase
``` http
POST /api/v1/products/:productId/purchases
```
Buy a product. **You need a token to use this route**

* Request body: 
```json
{
   "quantity": 2
}
```

* Success response: 
```json
HTTP status 200

{
   "..."
   "entity": {
      "purchase":{
         "price": 10,
         "quantity": 2,
         "total": 20
      },
      "product": {
         "_id": "123",
         "name": "product_name",
         "description": "product description",
         "price": 10,
         "popularity": 0
      }
   },
   "..."
}
```

* Failure responses: 

| Status | Reason                                         |
| ------ | ---------------------------------------------- |
| 404    | Product not found                              |
| 400    | Wrong parameter in the request body            |
| 422    | Not enough stock in the store                  |

***

### My purchases
``` http
GET /api/v1/me/purchases
```
_ no pagination, no sortable, no filtering, no field selection _ 

Get all the purchases of the current user. **You need a token to use this route**

* Success response: 
```json
HTTP status 200

{
   "..."
   "data": [
      {
         "purchase":{
            "price": 10,
            "quantity": 2,
            "total": 20
         },
         "product": {
            "_id": "123",
            "name": "product_name",
            "description": "product description",
            "price": 10,
            "popularity": 0
         }
      },
   ],
   "..."
}
```