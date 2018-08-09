## v1.0.2 Fixing bug
* Fixed error of already like a product when it has a like from another user

## v1.0.1 Fixing deleted product bug
* The following will produce a 404 response: 
   * Purchase inactive product 
   * Like inactive product
   * Unlike inactive product
* The inactive product won't be display in the My Likes route

## v1.0.0 Shopping and liking
* Adding Purchase Product route
* Adding Like Product route
* Adding Unlike Product route
* Adding My Purchases route
* Adding My Likes route
* Modifying List Products route 
   * Adding "popularity" to default product fields
   * Possibility to exclude the popularity field
   * Sorting by name and popularity

## v0.2.0 Adding product management
* Adding Create Product route
* Adding Delete Product route
* Adding Update Product route
* Adding List Products route 
   * Pagination
   * Search by name
   * Admin options to get products' stock and filter inactive products
* Saving log in the database each time a product is: 
  * created
  * deleted
  * updated

## v0.1.1 Adding test users credentials
* Adding the credentials of the test users into the Login route in Postman collection.

## v0.1.0 Adding security
* Adding API versioning
* Adding Login route
* Adding My Profile route (and security middleware)
* Adding Test Security routes

## v0.0.2 Fixing database dump
* Adding database restore files; changing the import files into the dump/import folder. 

## v0.0.1 Fixing Postman environment
* Fixing a misspelling in /postman/environments/applaudoTestHeroku.postman_environment.json file

## v0.0.0 Initial state
* Adding simple test routes to check the API start and runs as expected, locally and deployed for demo.
* Checking integration with [Heroku](https://www.heroku.com/)
* Initial README and installation guide.