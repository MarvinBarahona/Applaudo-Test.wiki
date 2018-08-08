### Like Product 
_Not implemented yet_
``` http
POST /api/v1/products/:productId/likes
```
Like a product. **You need a token to use this route**

* Request body: 
```json
{ }
```

* Success response: 
```json
HTTP status 200

{
   "..."
   "entity": {
      "productId": "product_id"
   },
   "..."
}
```

* Failure responses: 

| Status | Reason                                         |
| ------ | ---------------------------------------------- |
| 404    | Product not found                              |
| 422    | Product already liked                          |


***

### Unlike product 
_Not implemented yet_
``` http
DELETE /api/v1/products/:productId/likes
```
Unlike a product. **You need a token to use this route**

* Success response: 
```json
HTTP status 204
```

| Status | Reason                                         |
| ------ | ---------------------------------------------- |
| 404    | Like not found                                 |

***

### My Likes
_Not implemented yet_
``` http
GET /api/v1/me/likes
```
_ no pagination, no sortable, no filtering, no field selection _ 

Get all the likes of the current user. **You need a token to use this route**

* Success response: 
```json
HTTP status 200

{
   "..."
   "data": [
      {
         "id": "product_id",
         "name": "product name",
         "quantity": 2,
         "price": 100,
         "total": 200
      }
   ],
   "..."
}
```