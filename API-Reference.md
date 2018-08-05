## Base URL
All routes in the API uses the prefix _/api/{version}_, where version must be a version of the API. Currently, there's only the _v1_ version. 

***

## About the API
All the request, if success, returns a **request** key in the body of the response. This object contains: 
```json
{
   "request": {
      "uri": "/the/request/uri",
      "method": "POST|GET|PUT|PATCH|DELETE",
      "body": "request body or parameters", 
      "auth": "token_used... or empty" 
   }, 
   "..."
}
```

### GET requests
All GET request will provide the data in a **data** key in the response body. Additionally, the response body will contain: 

* **pagination** key, if paginated. Example: 
```json
{
   "..."
   "pagination": {
      "current": 1,
      "pages": 10,
      "size": 20, 
      "next": "/api/v1/next/path?page=2",
      "previous": "" 
   }, 
   "..."
}
```

* **sorted** key, if sorted. Example: 

```json
{
   "..."
   "sorted": [
      {
         "by": "field",
         "order": "ASC|DESC"
      }
   ], 
   "..."
}
```

* **filters** key, if filtered. Example: 

```json
{
   "..."
   "filters": [
      {
         "field": "fieldname",
         "value": "value_chosen",
         "type": "contain|equal|greater|...."
      }
   ], 
   "..."
}
```


* **select** key, if field selected. Example: 

```json
{
   "..."
   "select": {
      "field1": true,
      "field2": false  
   }, 
   "..."
}
```

### POST, PUT and PATCH requests
All of these request, if success, will have: 
* **entity** key with the entity object created or updated; and important related data. 
* **get** key with the route to get the single entity created or updated, if exists. 
* **list** key with the route to get all the entities, if exists. 

### DELETE request
All these request, if success, will return status 204: No Content. 


### Error handling. 
All request that has or require the Authorization header may return the following status:

| Status | Cause                                                                              |
| ------ | ---------------------------------------------------------------------------------- |
| 401    | Authorization header is required but hasn't been provided                          |
| 403    | The header is set but the token is invalid, expired or has no permission to access |

The other error status used in this API are: 

| Status | Cause                                                                              |
| ------ | ---------------------------------------------------------------------------------- |
| 400    | The request body has an invalid parameter value or some parameter is missing       |
| 404    | Some identifier (id or any other attribute) was not found in the database          |
| 422    | The request can't be completed successfully due to some reason                     |

The errors response body will contain the **errors** key as an array of string messages with the reason of the error. 

```json
{
   "errors": [
      "Error 1 meesage", 
      "Error 2 message"
   ]
}
```

***
  

## Overall
Here's an overall view of all the routes on the API: 

### Test routes
| Route                  | Name        | Description                             | Roles  |
| ---------------------- | ----------- | --------------------------------------- | ------ |
| _GET_ **/**            | Home        | Gets a greating message from the server | all    |
| _GET_ **/test**        | Test        | Gets database dump data                 | all    |
| _GET_ **/test/admin**  | Test admin  | Gets dump data only for admins          | admin  |
| _GET_ **/test/client** | Test client | Gets dump data only for clients         | client |

### Auth routes
| Route                  | Name        | Description           | Roles         |
| ---------------------- | ----------- | --------------------- | ------------- |
| _POST_ **/login**      | Login       | Authenticate users    | all           |
| _GET_ **/me**          | My Profile  | Get current user data | logged user   |

### Products 
| Route                             | Name           | Description                       | Roles |
| --------------------------------- | -------------- | --------------------------------- | ----- |
| _POST_ **/products**              | Create product | Create a new product              | admin |
| _PATCH_ **/products/:productId**  | Update product | Update a product's stock or price | admin |
| _DELETE_ **/products/:productId** | Delete product | Soft delete a product             | admin |
| _GET_ **/product**                | List products  | Get a list of all active products | all   |

### Purchase
| Route                   | Name            | Description           | Roles         |
| ----------------------- | --------------- | --------------------- | ------------- |
| _POST_ **/purchases**   | Create purchase | Create a new purchase | logged user   |
| _GET_ **/me/purchases** | My purchases    | Get my purchases      | logged user   |

### Liking
| Route                                   | Name           | Description      | Roles         |
| -------------------------------------   | -------------- | ---------------- | ------------- |
| _POST_ **/products/:productId/likes**   | Like product   | Like a product   | logged user   |
| _DELETE_ **/products/:productId/likes** | Unlike product | Unlike a product | logged user   |
| _GET_ **/me/likes**                     | My likes       | Get my likes     | logged user   |
