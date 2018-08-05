## Login process
The login involved two major design consideration: 
* The password are stored in the database using the [bcrypt package](https://www.npmjs.com/package/bcrypt)
* JWT are generated using the [jsonwebtoken package](https://www.npmjs.com/package/jsonwebtoken) and a custom secret. 

## Auth process
The auth process triggers on every request: 
1) [Authenticate the user](https://github.com/MarvinBarahona/Applaudo-Test/wiki/Main-functions#auth-middleware), to know what role does he has in the system (admin, client or anonymous)
1) Check if the [role of the user has permission](https://github.com/MarvinBarahona/Applaudo-Test/wiki/Database#security) to access the requested route. 
1) [Allow or denied](https://github.com/MarvinBarahona/Applaudo-Test/wiki/Auth-API-References#considerations) the access. 