First, be sure you have [MongoDB](http://www.mongodb.org/downloads) and [NodeJS](http://nodejs.org/) in your system.

### Install dependencies
Clone or download the project. In the project folder, run the next command:
```
npm install
```

**Note:** If the bcrypt package failt to install, [check this site](https://github.com/kelektiv/node.bcrypt.js/wiki/Installation-Instructions)


### Environment variables
Now, you need to set the environment variables in a file call ".env". You can just duplicate the sample.env file, rename it as just '.env' and use the default values; or you can set in here the values you need to change:
* NODE_ENV: Runtime environment for the app. It can be development or production, by convention. Currently, there isn't a difference between dev or prod execution.
* PORT: port to run the app. Default is 4000.
* DB_URI: MongoDB connection URI. Default is localhost:27017.
* DB_NAME: Database name. Default is "applaudo".
* APP_SECRET: secret to sign Json Web Tokens. You can set your own. Default is "applaudo-test".


### Start the app
To start the project, run the command :
```
npm run start
```

You should now see the next messages in the console:
![console message](https://vxufua.bn.files.1drv.com/y4mnhNPr0OM3JLo7Bi00xWjqIYKVWDOlx6c4Gxaw86Lsy-Dn9M5JU7mSeo6EvD7vsxkTSRBK5fEPvwOEK1SMkQIZmSTXVC5vDkC6ELauOGve2KABv2PjuEszjz8g2C9Kr87LEbj1dPdQQKfgc4wBQAcER0N_45qgqMy3fq-vS5Ns-ncws9b_gObhmy-yXPxvLh9ZUzhDuJ8q5zQ4Clal-xlpQ?width=817&height=177&cropmode=none)


### Development
Another way to start the API is by the command: 
```
npm run serve
```

This will start the app using nodemon,so every time some file in the src folder changes, it will restart the app.

The repository use [Git Flow](https://github.com/nvie/gitflow) if you want to add new features, please init git flow in your local project (with all the defaults values). Also, track the remote develop branch. 


***


## Load database
You can find a [dump of the database in the repository](https://github.com/MarvinBarahona/Applaudo-Test/tree/master/dump). In here, there's two folders: _import_ that contains only the data, and _restore_ the contains data and metadata to restore the database. 

There are several ways to import the data into the database in MongoDB. The most commons are via [mongoimport tool](https://docs.mongodb.com/manual/reference/program/mongoimport/) or via [MongoDB Compass](https://docs.mongodb.com/compass/master/import-export/#import-data-into-a-collection)

To restore the database, we use the [mongorestore tool](https://docs.mongodb.com/manual/reference/program/mongoimport/). By the time this project in been develop, MongoDBCompass don't support restoring. 

Here's a example of how to import with each of two import options above and one on how to restore. 

### mongorestore
Like mongoimport, mongorestore is a command line tool installed with MongoDB server; but, unlike mongoimport, this restore the state of collection (data and metadata). It also support restoring multiple collections at once. On the project root, run the command: 

```
mongorestore --db applaudo dump/restore --drop
```

This will load all the data from this folder into the database applaudo. The --drop option clean the database before restoring. 

### mongoimport
mongoimport is a command line tool installed with MongoDB Server. In linux SO, it's in the mongodb-org-tools packages.

To import data to the database, run the next command in the project root: 

```
mongoimport --db applaudo dump/import/<<filename>> --drop
```

This will load the content of the file into a collection in the applaudo database, name as the file. The --drop option clean the collection before importing the data (to avoid duplicated documents). _You should run this command for every file in the import folder_ to get all the data in this folder. 
 
### Compass
In MongoDB Compass, you must create the database with the name _applaudo_ and all the colletions, named as every file in the [import folder](https://github.com/MarvinBarahona/Applaudo-Test/tree/master/dump/import). If you have created a collection of the folder previously, drop it and create it again to ensure you have the right documents in the collection. 

After this, use the option Collection->Import data, and select the matching file. _You should do this for every file in the import folder._ 


***


## Postman collection
[Postman](https://www.getpostman.com/) is a tool mainly used to test APIs. 

In the [postman folder](https://github.com/MarvinBarahona/Applaudo-Test/tree/master/postman), there's is a folder named _environments_. This [postman environments](https://www.getpostman.com/docs/v6/postman/environments_and_globals/manage_environments) are use to have the same collection but with differents API base URL: 
* applaudoTestLocal environment has the base URL pointing to localhost. 
* applaudoTestHeroku environment points to the Heroku demo deploy base URL. 

You must import at least on of this environments to use the postman collection later.

To import the environments and the collection, use the File->Import option (or the Import button in the Postman plugin). 

![import-button](https://wrufua.bn.files.1drv.com/y4mfKZTeHz4Upvunx8KWV4HKdLdEuMxGJQbaYbGadNQgA7jSwReBmqkn2sOZ4FQ3Kk_B6UP1xRttypuqemSjUbXX13PGRaT3ZW1FYcwUNWrVH4MI-6-sgDp_ntt0AH2EHV3fQgCQWMgRTsOPnQW4HOiv8JSZR2NJKcIBk217srpScRbh21LyxiK50Dg8VgBjY4wU6LUtJMROCB3TB-peRBO-Q?width=312&height=174&cropmode=none)

In here, you can "Import folder" and select the postman folder from the repository. Once you do this, you should see some notifications for importing two environments and one collection. You can select one environment and use the collection now. 

![chooose-environment](https://wbufua.bn.files.1drv.com/y4m88vZ56bjzwOozxo6ZUKDPCpVqWSneApCH6p9xrVljrXGWoRvKpZoO1C8kPKXXGOdXvN_rmKaMpjclnkz2kk_h25FYb7UdSEjeIWMOy1K_b6uL4hQ0bJQi8Htq65u6sLsOO23Ssp_fdBfceePyic4UabFmymmz-ttVneGFyOsRROs8Y9Dlap136ou3ToUXwLWzPbolPNHbZZGpr3R1tTI0w?width=657&height=273&cropmode=none)

The collection is configure to user OAuth2 via Authorization header. You must set the token in the 'Collection Edit' window: 
![postman-set-token](https://vhwe2w.bn.files.1drv.com/y4ma2NlOJHr_ogx5wDVD9fse0lytl_XO0ejkEpxvuJa7jXqvZdbthrwCZHaF5Dfe18BjpuVKzM1BxOEgsPCdqKJKncKC5y4cwKlfAyC-pVXJ9_FeL9lcV5k_MUdbsZnQ7FDxAp4oDyZJUVbWp5A3-CXUcX0GikY7kQF0gQZCShsPqjRN42xume_nZhobNX2RAN7OWLN8R8e9w7x6sv6YviVEQ?width=804&height=409&cropmode=none)

**Note:** [The token expires](https://github.com/MarvinBarahona/Applaudo-Test/wiki/API-Reference#considerations), you may have to change this token often. 

### Test users
Test users' credentials are specified in the description of the Login route in the collection.

![postman-test-users](https://vxwe2w.bn.files.1drv.com/y4mGi6hWPUthQYQlulFGhC4NlHPH6h1Bul9VWlnRwtwqew2hIUPdw7ANS5pMLhPuWp2W087sSjUKyH_QUXyO8TWEHxtK2v8MnZRim4zTGMtnP1OSqu0dwVJpC644nMsUVAkfBQloVBTJ2whCTkdIeHfcunZmVnR83v23emSUwS_PBi2Lx6at_hH-fjesI8k5bR3Ya8XZS6lZ-iqTDgYUHsbXw?width=481&height=547&cropmode=none)

