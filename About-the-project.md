This project has been develop using the MEAN stack. This is the back end (NodeJS and Express framework), and the front end (the Angular part) will be develop in another repository. You can check all the packages used in the [technologies section](https://github.com/MarvinBarahona/Applaudo-Test/wiki/Main-technologies-and-packages)

## Requirements and work flow
This is a REST API for a small snack store. You can see a full list of the original requirements [in the requirements section](https://github.com/MarvinBarahona/Applaudo-Test/wiki/Requirements)

The work flow, as described in the [planning section](https://github.com/MarvinBarahona/Applaudo-Test/wiki/Planning)
involved a
1. First part to init the structure of the project. This is [release v0.0.0](https://github.com/MarvinBarahona/Applaudo-Test/releases/tag/v0.0.0)
2. Design and documentation of the design.
3. Code the project and adjust the documentation to the actual results.
   1. Security requirements (v0.1.0)
   2. Products management (v0.2.0)
   3. Shopping and liking (v1.0.0)

### Git flow
This repository uses [Git Flow by Vincent Driessen](https://github.com/nvie/gitflow), as a tool to follow his branching model. On his model, the _master_ branch is for releases only an therefore, all developing should be done in another branch, commonly call _develop_.

All pieces of code were develop in _features_, branches with a purpose. After the purpose is archived, the feature branch is merged on the develop branch. 

After all the features of a _release_ are done, it's time to merge develop and master. For a full explanation of gitflow, [check this guide](https://nvie.com/posts/a-successful-git-branching-model/)

### Versioning
Until notice, the API version is v1.0. All features added to this version will be always available, at least something must change for security or deprecation reasons. The changes will be notified in the [changelog](https://github.com/MarvinBarahona/Applaudo-Test/wiki/Changelog). You can also check the [project planning](https://github.com/MarvinBarahona/Applaudo-Test/wiki/Planning) for more details about current and futures releases planning. 

## Demo deploy
It's integrated with [Heroku](https://www.heroku.com/). It's integrated, every push to master triggers a new deploy of the app. You can see how to [integrate Github and Heroku](https://devcenter.heroku.com/articles/github-integration)

The base URL of the REST API is https://applaudo-test.herokuapp.com/ 

[MongoDB Atlas](https://www.mongodb.com/cloud/atlas) is the DBaaS to deploy this proyect. The DB connections URI is set in Heroku using its environment variables. 
