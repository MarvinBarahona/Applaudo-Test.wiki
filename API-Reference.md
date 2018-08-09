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
All GET request will provide the data in a **data** key in the response body. If the data is an array, there will be a **data_size** key with the data array length. 

Additionally, the response body will contain: 

#### Pagination
If pagination is supported, you can use *page* and *page_size* options:
```http
GET /api/v1/example?page=1&page_size=10
```
 
* **pagination** key in response, if paginated. Example: 
```json
{
   "..."
   "pagination": {
      "current": 1,
      "pages": 10,
      "size": 10, 
      "next": "/api/v1/next/path?page=2",
      "previous": "" 
   }, 
   "..."
}
```

#### Sorting
If sortable, you can use *sort* and *sort_order* options:
```http
GET /api/v1/example?sort=field1;field2&sort_order=DESC;ASC
```

* **sorted** key in response, if sorted. Example: 

```json
{
   "..."
   "sorting": [
      {
         "by": "field1",
         "order": "DESC"
      },
      {
         "by": "field2",
         "order": "ASC"
      }
   ], 
   "..."
}
```

#### Filtering
If filters are supported, you can use *filter*, *filter_value* and *filter_type* options:
```http
GET /api/v1/example?filter=field1;field2&filter_value=12;example&filter_type=equal;contains
```

* **filters** key in response, if filtered. Example: 

```json
{
   "..."
   "filters": [
      {
         "field": "field1",
         "value": 12,
         "type": "equal"
      },
      {
         "field": "field2",
         "value": "example",
         "type": "contains"
      }
   ], 
   "..."
}
```

#### Field selection
If field selection is supported, you can use *include* and *exclude* options:
```http
GET /api/v1/example?include=field1&exclude:field2
```
Include fields are added to defaults fields, and exclude fields are removed from defaults fields. 


* **select** key in response, if field selected. Example: 

```json
{
   "..."
   "select": [
      {
         "field": "field1",
         "type": "include"
      },
      {
         "field": "field2",
         "type": "exclude"
      },
   ], 
   "..."
}
```

### POST, PUT and PATCH requests
All of these request, if success, will have: 
* **entity** key with the entity object created or updated; and important related data. 
* **get** key with the route to get the single entity created or updated, if exists. 
* **list** key with the route to get all the entities, if exists. 
* **delete** key with the route to delete the entity, if exists.
* **patch**, **put** key to update the entity, if exists. (Not set if the current request is PATCH or PUT, respectively) 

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