### Create purchase
_Not implemented yet_
``` http
POST /api/v1/purchases
```
Buy a product. **You need a token to use this route**

* Request body: 
```json
{
   "productId": "product_id",
   "quantity": 2
}
```

* Success response: 
```json
HTTP status 200

{
   "..."
   "entity": {
      "productId": "product_id",
      "quantity": 2,
      "total": 20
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
_Not implemented yet_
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
         "id": "product_id",
         "name": "product name"
      }
   ],
   "..."
}
```