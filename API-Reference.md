## Overall
Here's an overall view of all the routes on the API: 

### Test routes
| Route                  | Name        | Description                             | Roles                    |
| ---------------------- | ----------- | --------------------------------------- | ------------------------ |
| _GET_ **/**            | Home        | Gets a greating message from the server | admin, client, anonymous |
| _GET_ **/test**        | Test        | Gets database dump data                 | admin, client, anonymous |
| _GET_ **/test/admin**  | Test admin  | Gets dump data only for admins          | admin                    |
| _GET_ **/test/client** | Test client | Gets dump data only for clients         | client                   |

### Auth routes
| Route                  | Name        | Description           | Roles                    |
| ---------------------- | ----------- | --------------------- | ------------------------ |
| _POST_ **/login**      | Login       | Authenticate users    | admin, client anonymous  |
| _GET_ **/me**          | My Profile  | Get current user data | admin, client            |

### Products 
| Route                             | Name           | Description                       | Roles                    |
| --------------------------------- | -------------- | --------------------------------- | ------------------------ |
| _POST_ **/products**              | Create product | Create a new product              | admin                    |
| _PATCH_ **/products/:productId**  | Update product | Update a product's stock or price | admin                    |
| _DELETE_ **/products/:productId** | Delete product | Soft delete a product             | admin                    |
| _GET_ **/product**                | List products  | Get a list of all active products | admin, client, anonymous |

### Purchase
| Route                   | Name            | Description           | Roles         |
| ----------------------- | --------------- | --------------------- | ------------- |
| _POST_ **/purchases     | Create purchase | Create a new purchase | admin, client |
| _GET_ **/me/purchases** | My purchases    | Get my purchases      | admin, client |

### Liking
| Route                                   | Name           | Description      | Roles         |
| -------------------------------------   | -------------- | ---------------- | ------------- |
| _POST_ **/products/:productId/likes**   | Like product   | Like a product   | admin, client |
| _DELETE_ **/products/:productId/likes** | Unlike product | Unlike a product | admin, client |
| _GET_ **/me/likes**                     | My likes       | Get my likes     | admin, client |

***

## Possible status
