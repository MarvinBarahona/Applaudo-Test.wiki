### Create Product
``` http
POST /api/v1/products
```
Create a new product. **You need an admin token to use this route**

* Request body: 
```json
{
   "name": "product name",
   "description": "product description",
   "price": 100,
   "stock": 20
}
```

* Success response: 
```json
HTTP status 200

{
   "..."
   "entity": {
      "_id": "product_id",
      "name": "product name",
      "description": "product description", 
      "price": 100,
      "stock": 20
   },
   "..."
}
```

* Failure responses: 

| Status | Reason                                         |
| ------ | ---------------------------------------------- |
| 400    | Missing or wrong parameter in the request body |

***

### Update Product
``` http
PATCH /api/v1/products/:productId
```
Update the stock or price of a product. **You need an admin token to use this route**

* Request body: 
```json
{
   "price": 100 "(optional)",
   "stock": 20 "(optional, could be zero)"
}
```

* Success response: 
```json
HTTP status 200

{
   "..."
   "entity": {
      "_id": "product_id",
      "name": "product name",
      "description": "product description", 
      "price": 100,
      "stock": 20
   },
   "..."
}
```

* Failure responses: 

| Status | Reason                                         |
| ------ | ---------------------------------------------- |
| 404    | Product not found (inactive)                   |
| 400    | Wrong parameter in the request body            |

***

### Delete Product
``` http
DELETE /api/v1/products/:productId
```
Soft delete a product. You can only delete product if the stock is 0.  **You need an admin token to use this route**

* Success response: 
```json
HTTP status 204
```

* Failure responses: 

| Status | Reason                                         |
| ------ | ---------------------------------------------- |
| 404    | Product not found (inactive)                   |
| 422    | If stock is greater than 0                     |

***

### List Products
``` http
GET /api/v1/products
```
_**paginated, sortable (pending), filtering, field selection**_

Get all the active products. **You don't need a token to use this route**

   * Pagination: page size from 5 to 20. Default page size is 5 and default page is 1.  
   * Sort by: name or *popularity (likes) (pending)* 
   * Filtering by: name contains <<string>>; active equal <<boolean>> (for admins only) 
   * Field selection: include stock (for admins only), *exclude popularity (pending).* 

* Success response: 
```json
HTTP status 200

{
   "..."
   "data": [
      {
         "id": "product_id",
         "name": "product name",
         "description": "product description", 
         "price": 100,
         "popularity": 200
      }
   ],
   "..."
}
```


* Failure responses: 

| Status | Reason                                         |
| ------ | ---------------------------------------------- |
| 400    | Invalid query options                          |
| 422    | Invalid page size                              |