First, be sure you have [MongoDB](http://www.mongodb.org/downloads) and [NodeJS](http://nodejs.org/) in your system.

Clone or download the project. In the project folder, run the next command:
```
npm install
```

Now, you need to set the environment variables in a file call ".env". You can just duplicate the sample.env file, rename it as just '.env' and use the default values; or you can set in here the values you need to change:
* NODE_ENV: Runtime environment for the app. It can be development or production, by convention. Currently, there isn't a difference between dev or prod execution.
* PORT: port to run the app. Default is 4000.
* DB_URI: MongoDB connection URI. Default is localhost:27017.
* DB_NAME: Database name. Default is "applaudo".

To start the project, run the command :
```
npm run start
```

You should now see the next messages in the console:
![console message](https://vxufua.bn.files.1drv.com/y4mnhNPr0OM3JLo7Bi00xWjqIYKVWDOlx6c4Gxaw86Lsy-Dn9M5JU7mSeo6EvD7vsxkTSRBK5fEPvwOEK1SMkQIZmSTXVC5vDkC6ELauOGve2KABv2PjuEszjz8g2C9Kr87LEbj1dPdQQKfgc4wBQAcER0N_45qgqMy3fq-vS5Ns-ncws9b_gObhmy-yXPxvLh9ZUzhDuJ8q5zQ4Clal-xlpQ?width=817&height=177&cropmode=none)