### Login
*Not implemented yet*
```http
POST /api/v1/login
```

Authenticate users, using a username and password. If successful, it will return a JWT to be use to authenticate in future requests. **Set this token in the Authorization header of the future request.**

* Request body: 
```json
{
   "username": "your_username",
   "password": "your_password"
}
```

* Success response:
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

* Failure responses: 

| Status | Reason                                     |
| ------ | ------------------------------------------ |
| 400    | Missing some parameter in the request body |
| 404    | Invalid username (not found)               |
| 422    | Wrong password                             |

***

### My Profile
*Not implemented yet*
```http
GET /api/v1/me
```
_no pagination, no sortable, no filtering, no field selection_

Gets the data of the current user. **You need a token to use this route.**

* Success response:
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

