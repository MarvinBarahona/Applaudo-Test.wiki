Here's an overall view of all the routes on the API: 

### Test routes
| Route                  | Name        | Description                             | Roles  |
| ---------------------- | ----------- | --------------------------------------- | ------ |
| _GET_ **/**            | [Home](https://github.com/MarvinBarahona/Applaudo-Test/wiki/Test-API-Reference#home)        | Gets a greating message from the server | all    |
| _GET_ **/test**        | [Test](https://github.com/MarvinBarahona/Applaudo-Test/wiki/Test-API-Reference#test)        | Gets database dump data                 | all    |
| _GET_ **/test/admin**  | [Test Admin](https://github.com/MarvinBarahona/Applaudo-Test/wiki/Test-API-Reference#test-admin)  | Gets dump data only for admins          | admin  |
| _GET_ **/test/client** | [Test Client](https://github.com/MarvinBarahona/Applaudo-Test/wiki/Test-API-Reference#test-client) | Gets dump data only for clients         | client |

### Auth routes
| Route                  | Name        | Description           | Roles         |
| ---------------------- | ----------- | --------------------- | ------------- |
| _POST_ **/login**      | [Login](https://github.com/MarvinBarahona/Applaudo-Test/wiki/Auth-API-References#login)       | Authenticate users    | all           |
| _GET_ **/me**          | [My Profile](https://github.com/MarvinBarahona/Applaudo-Test/wiki/Auth-API-References#my-profile)  | Get current user data | logged user   |

### Products 
| Route                             | Name           | Description                       | Roles |
| --------------------------------- | -------------- | --------------------------------- | ----- |
| _POST_ **/products**              | [Create Product](https://github.com/MarvinBarahona/Applaudo-Test/wiki/Products-API-References#create-product) | Create a new product              | admin |
| _PATCH_ **/products/:productId**  | [Update Product](https://github.com/MarvinBarahona/Applaudo-Test/wiki/Products-API-References#update-product) | Update a product's stock or price | admin |
| _DELETE_ **/products/:productId** | [Delete Product](https://github.com/MarvinBarahona/Applaudo-Test/wiki/Products-API-References#delete-product) | Soft delete a product             | admin |
| _GET_ **/product**                | [List Products](https://github.com/MarvinBarahona/Applaudo-Test/wiki/Products-API-References#list-products)  | Get a list of all active products | all   |

### Purchase
| Route                   | Name            | Description           | Roles         |
| ----------------------- | --------------- | --------------------- | ------------- |
| _POST_ **/purchases**   | [Create Purchase](https://github.com/MarvinBarahona/Applaudo-Test/wiki/Purchase-API-References#create-purchases) | Create a new purchase | logged user   |
| _GET_ **/me/purchases** | [My Purchases](https://github.com/MarvinBarahona/Applaudo-Test/wiki/Purchase-API-References#my-purchases)    | Get my purchases      | logged user   |

### Liking
| Route                                   | Name           | Description      | Roles         |
| -------------------------------------   | -------------- | ---------------- | ------------- |
| _POST_ **/products/:productId/likes**   | [Like Product](https://github.com/MarvinBarahona/Applaudo-Test/wiki/Linking-API-References#like-product)   | Like a product   | logged user   |
| _DELETE_ **/products/:productId/likes** | [Unlike Product](https://github.com/MarvinBarahona/Applaudo-Test/wiki/Linking-API-References#unlike-product) | Unlike a product | logged user   |
| _GET_ **/me/likes**                     | [My Likes](https://github.com/MarvinBarahona/Applaudo-Test/wiki/Linking-API-References#my-likes)       | Get my likes     | logged user   |