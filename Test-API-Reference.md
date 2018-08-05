### Home
``` http
GET /api/v1
```
Get a greeting message from the server. **You don't need a token to use this route**
* Success response: 
```json
{
   "some": "greeting message"
}
```

***

### Test
``` http
GET /api/v1/test
```
Get some dump data from the server. **You don't need a token to use this route**

* Success response: 
```json
{
   "some": "dump data"
}
```

***

### Test Admin
_Not implemented yet_
``` http
GET /api/v1/test/admin
```
Get some dump data from the server. **You need an admin token to use this route**

* Success response: 
```json
{
   "some": "dump data"
}
```

***

### Test Client
_Not implemented yet_
``` http
GET /api/v1/test/client
```
Get some dump data from the server. **You need a client token to use this route**

* Success response: 
```json
{
   "some": "dump data"
}
```