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

### Login
** Not implemented yet **
```http
POST /api/v1/login
```

Authenticate users, using a username and password. If successful, it will return a JWT to be use to authenticate in future requests. ** Set this token in the Authorization header of the future request **.

Request body: 
```json
{
   "username": "your_username",
   "password": "your_password"
}
```

Response if success:
```json
HTTP status 200

{
   "..."
   "entity": {
      "username": "your_username",
      "name": "Your name", 
      "role": "Your role",
      "token": "your_jwt...."
   },
   "..."
}
```

Failure responses: 

| Status | Reason                                     |
| ------ | ------------------------------------------ |
| 400    | Missing some parameter in the request body |
| 404    | Invalid username (not found)               |
| 422    | Wrong password                             |

***

### My Profile
** Not implemented yet **
```http
GET /api/v1/me
```

_no pagination, no sortable, no filtering, no field selection_

Gets the data of the current user. You need a token to use this route. 

Response if success:
```json
HTTP status 200

{
   "..."
   "data": {
      "username": "your_username",
      "name": "Your name", 
      "role": "Your role"
   }
}
```

