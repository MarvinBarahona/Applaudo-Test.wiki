## Request middleware
See [full source code](https://github.com/MarvinBarahona/Applaudo-Test/blob/master/src/config/express.js)

```javascript
function(req, res, next){
  var token = req.headers.authorization || "";
  var uri = req.path;
  var method = req.method;

  var body = {};

  // If the request has a body, use it; else, use the query parameters of GET request. 
  if(method == 'POST' || method == 'PATCH' || method == 'PUT') body = req.body;
  else if(method == 'GET') body = req.query;

  // Set the request object in the request and continue. 
  req.object = {
    uri: uri,
    method: method,
    body: body,
    auth: token
  }

  next();
}
```

## Error handling
See [full source code](https://github.com/MarvinBarahona/Applaudo-Test/blob/master/src/config/express.js)

```javascript
function(err, req, res, next){
  var status = err.status || 500;
  var errors = err.errors;

  // If status is 500 or unset, hide errors. 
  if(status == 500){
    errors = ["Server error, please report!"];
    console.log(err);
  }

  res.status(status).json({errors: errors});
}
```

## Auth middleware
See [full source code](https://github.com/MarvinBarahona/Applaudo-Test/blob/master/src/helpers/auth.js)

```javascript
// Middleware to check the token before getting to the route.
// Return error if the token has no access or is invalid.
function checkToken(req, res, next){

  //  Get user from the token.
  getUser(req.object.auth).then(function(auth){
    //  Set the auth info in the request.
    req.auth = auth;

  // Check permission.
    return checkPermission(req.object.method + " " + req.object.uri, auth.role);
  }).then(function(allowed){

    // If allowed, continue.
    if(allowed) next();

    // If response is false, not allowed.
    else return Promise.reject({name: 'NotAllowed'});

  // Return failure response.
  }).catch(function(error){
    // Anonymous user fail: token needed.
    if(error.name == 'NotAllowed' && req.object.auth == "") res.status(401).json({errors: ["Need a token to access"]});

    // Logged user fail: not allowed.
    else if(error.name == 'NotAllowed' && req.object.auth != "") res.status(403).json({errors: ["Token not allowed to access"]});

    // Token expired.
    else if(error.name == 'TokenExpiredError') res.status(401).json({errors: ["Expired token"]});

    // Invalid token.
    else if(error.name == 'JsonWebTokenError') res.status(401).json({errors: ["Invalid token"]});

    // Else: server error.
    else res.status(500).json({errors: ["Server error, please report!"]})
  });
};
```