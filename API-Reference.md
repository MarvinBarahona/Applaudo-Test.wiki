## Base URL
All routes in the API uses the prefix _/api/{version}_, where version must be a version of the API. Currently, there's only the _v1_ version. 

***

## Common behaviours 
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

*** 

## API Auth
The API uses the Authorizarion HTTP header to authenticate and authorize the user to use some of the routes. A user has authorization if his role has the permission to access to the route, [related in the database](https://github.com/MarvinBarahona/Applaudo-Test/wiki/Database#security). 

You should check which roles has the permission to access each route in the [API references](https://github.com/MarvinBarahona/Applaudo-Test/wiki/API-Reference)

The Authorization header must contain the [JSON web token(JWT)](https://jwt.io/introduction/) obtained at the login.

### Considerations: 
1) The JWT *expired after 2 hours*. After this, you must obtain another JWT. 
1) If you send a JWT the API will try to validate it, even if you're trying to access to a public (all users allowed) route. 
1) Try to access via an expired or invalid token will return HTTP *status 401*. 
1) Try to access with a valid token, but not with the right role, will return HTTP *status 403*.

***

## Error handling. 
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
      "Error 1 message", 
      "Error 2 message"
   ]
}
```