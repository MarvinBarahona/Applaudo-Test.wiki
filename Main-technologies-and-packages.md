[At the end of this page](https://github.com/MarvinBarahona/Applaudo-Test/wiki/Main-technologies-and-packages#versions) you can find the reference and version of all the main packages used. 

This project has been develop using the MEAN stack. This is the back end (**NodeJS** and **Express** framework), that retrieves the data from a **MongoDB** database. **Angular** is use for the front end. 

This doesn't use ES6 syntax for import packages, so [Babel](https://www.npmjs.com/package/babel-cli) isn't used. 

It uses Promises instead of callbacks in all custom functions that requires it; and in the packages that allow both, as Mongoose.  

## Dependencies
There's two main packages: the framework **express**, to create the API; and the ODM **mongoose** to transform the database document into NodeJS objects.  

In order to use the request parameters as the body of the request, **body-parser** is set as middleware for JSON request. This way, only JSON request passes as body, and any other type (XML, URL encoded, etc.) won't pass any data to the controller functions, so will fail. 

Another middleware set to Express is **morgan**, that prints in the console a log of all request received, useful in develop and auditions. 

To manage environments variables in a secret file, one of the best options y place it in a .env file and the package **dotenv**. This simple file store sensitive data of the app, such as database connections. 

To store the passwords in the database, the strings are encrypted using **bcrypt**. In the login process, the same package is use to compare validate the password. 

If the password match, the user get a token to authenticate and authorize himself in the following request. To sign and decode the tokens, the app uses **jsonwebtoken** package. 

## Dev dependencies
If you want, you can start the app locally by following the [installation guide](https://github.com/MarvinBarahona/Applaudo-Test/wiki/Installation)

It uses **nodemon** to reload the app when files in the src folder changes; very useful in develop. 

## Versions

This project is currently develop in: 
* [NodeJS](https://nodejs.org) 8.11.3 ([NPM](https://www.npmjs.com/) 5.6.0)
* [MongoDB](https://www.mongodb.com/) 3.6

### Packages: 
* [express](https://www.npmjs.com/package/express) 4.16.3
* [mongoose](https://www.npmjs.com/package/mongoose) 5.2.6
* [body-parser](https://www.npmjs.com/package/body-parser) 1.18.3
* [morgan](https://www.npmjs.com/package/morgan) 1.9.0
* [dotenv](https://www.npmjs.com/package/dotenv) 6.0.0
* [bcrypt](https://www.npmjs.com/package/bcrypt) 3.0.0
* [jsonwebtoken](https://www.npmjs.com/package/jsonwebtoken) 8.3.0
* [nodemon](https://www.npmjs.com/package/nodemon) 1.18.3