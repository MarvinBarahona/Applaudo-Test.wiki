### Create Product
_Not implemented yet_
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
      "id": "product_id",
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
_Not implemented yet_
``` http
PATCH /api/v1/products/:productId
```
Update the stock or price of a product. **You need an admin token to use this route**

* Request body: 
```json
{
   "price": 100 "(optional)",
   "stock": 20 "(optional)"
}
```

* Success response: 
```json
HTTP status 200

{
   "..."
   "entity": {
      "id": "product_id",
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
| 404    | Product not found                              |
| 400    | Wrong parameter in the request body            |

***

### Delete Product
_Not implemented yet_
``` http
DELETE /api/v1/products/:productId
```
Soft delete a product. **You need an admin token to use this route**

* Success response: 
```json
HTTP status 204
```

* Failure responses: 

| Status | Reason                                         |
| ------ | ---------------------------------------------- |
| 404    | Product not found                              |

***

### List Products
_Not implemented yet_
``` http
GET /api/v1/products
```
_**paginated (pending), sortable (pending), filtering (pending), field selection (pending)**_

Get all the active products. **You don't need a token to use this route**

   * Pagination: page size from 5 to 20. 
   * Sort by: name or popularity (likes) 
   * Filtering by: name contains.
   * Field selection: include stock (for admins only), exclude popularity. 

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