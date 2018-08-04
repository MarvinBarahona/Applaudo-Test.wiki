First, be sure you have [MongoDB](http://www.mongodb.org/downloads) and [NodeJS](http://nodejs.org/) in your system.

### Install dependencies
Clone or download the project. In the project folder, run the next command:
```
npm install
```


### Environment variables
Now, you need to set the environment variables in a file call ".env". You can just duplicate the sample.env file, rename it as just '.env' and use the default values; or you can set in here the values you need to change:
* NODE_ENV: Runtime environment for the app. It can be development or production, by convention. Currently, there isn't a difference between dev or prod execution.
* PORT: port to run the app. Default is 4000.
* DB_URI: MongoDB connection URI. Default is localhost:27017.
* DB_NAME: Database name. Default is "applaudo".


### Start the app
To start the project, run the command :
```
npm run start
```

You should now see the next messages in the console:
![console message](https://vxufua.bn.files.1drv.com/y4mnhNPr0OM3JLo7Bi00xWjqIYKVWDOlx6c4Gxaw86Lsy-Dn9M5JU7mSeo6EvD7vsxkTSRBK5fEPvwOEK1SMkQIZmSTXVC5vDkC6ELauOGve2KABv2PjuEszjz8g2C9Kr87LEbj1dPdQQKfgc4wBQAcER0N_45qgqMy3fq-vS5Ns-ncws9b_gObhmy-yXPxvLh9ZUzhDuJ8q5zQ4Clal-xlpQ?width=817&height=177&cropmode=none)

Another way to start the API is by the command: 
```
npm run serve
```

This will start the app using nodemon,so every time some file in the src folder changes, it will restart the app.


## Load database
You can find a [dump of the database in the repository](https://github.com/MarvinBarahona/Applaudo-Test/tree/master/dump)

There are several ways to load the data into the database in MongoDB. The most commons are via [mongoimport tool](https://docs.mongodb.com/manual/reference/program/mongoimport/) or via [MongoDB Compass](https://docs.mongodb.com/compass/master/import-export/#import-data-into-a-collection)

Here's a example of how to import with each of this two options.  

### mongoimport
mongoimport is a command line tool installed with MongoDB Server. To import data to the database