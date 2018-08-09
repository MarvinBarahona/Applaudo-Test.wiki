### Like Product 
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
| 404    | Product not found (deleted)                    |
| 422    | Product already liked                          |


***

### Unlike product 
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
| 404    | Like or product not found (deleted)            |

***

### My Likes
``` http
GET /api/v1/me/likes
```
_no pagination, no sortable, no filtering, no field selection_ 

Get all the likes of the current user. **You need a token to use this route**

* Success response: 
```json
HTTP status 200

{
   "..."
   "data": [
      {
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