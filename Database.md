## Overall
The next picture shows the overall database model: 

![database-overall](https://xbufua.bn.files.1drv.com/y4m_rb-fvxX1O3ymd481wk5cVJxdaFQ2B-BJz2ZAXDEGOccfXilYVROEv27hVfrQD2ty6YupbXv5YigA3psOuufHrtKBkIXVk9wehjRYUcH5rBP4L9lsysfpwdh4Dd2_r4aTTvcOiMgjA0yihm31mgOWjsw-UzRmx6_y4b_rFDAtSPhFfXCjEFkH3vs-n6R5WrU1FM0UZJoPkB4PwBM7f6dtg?width=992&height=765&cropmode=none)

As this is a Document Oriented Database, the relations between entities may be implemented as "referenced" separate entities, or "embedded" an entity into another. To get a full explanation, the model is divided in two parts: Security and Business. 

***

## Security
![database-security](https://uxwe2w.bn.files.1drv.com/y4m16ECmrJeO_I-0-J-lI_Yom75vXfCVUhcc1V8MaqUgt2Am80uvKoig7JpCXVzcvN1jlgzcmqRmIVAWVPCbrk851WVzPd6lvhWrhMYK78ARNeeNsvw4CCK2NrTwXcRc09pdLT8N4Vz2GrrmDqeOVDlME1kpDg5tz4TcuBzDRor3oIQLRNxUZzA6UtU55rW1tJEL2lCFcPW1KLsLkRaP7U9dg?width=713&height=401&cropmode=none)

* Each _User_ has his auth data: username, an string without spaces; and the encrypted password. 
* Also, each _User_ has a _Role_. **User-Role is a referenced relation**, the User know his Role. 
* Each _Role_ has a name and a list of Permissions. **Role-Permission is a embedded relation**, the Role has an array of the its permissions (a array of string) 
* The _Permission_ is a string equal to the path of a route in the API. 

***

## Business
![database-business](https://vbwe2w.bn.files.1drv.com/y4mQxaM2cuB44DQcAwwaueV6Gkjjku6BeMp83aM7hPW5O2uSbq7FHXwcwFotOIU9UL6IQBNJ2IO3T1D3SuPrM3hxcnUMjYtobB0vEoG3Bo11GPVqoP9l8fnLpAv6IRcXvY-yy2kkL9VLj2UdD_ZBrZWKiJKaJ9VVwE1Ti50xh38wN81_PcvSZk4juecJrQy_H5WtXPqM0PGb1kSdsvA-K14Xw?width=880&height=666&cropmode=none)

### Products
* Each _Product_ is identified by a name and a description. 
* The price and the stock are integers. The price is given in cents, avoiding the use or float number with two decimals. 
* The product entity has soft deletion, using the attribute active. 
* The likes to the product are counted by the popularity attribute. This is use for querying by popularity. 

### Product Log
* Every transaction involving a product it logged into with the _Product Log_ entity. It has a type, that could be: 
   * Create: some user create the product.
   * Update: some user change the stock or the price of the product. 
   * Delete: some user deleted the product (set active to false)
   * Purchase: some user buy this product. 
* The log has the date of creation. 
* **ProductLog-Product is a referenced relation**, the Product Log has a Product. 
* Also, **ProductLog-User is a referenced relation**, the Product Log has a User. 

* There is a need to store additional data of the Product Log. Each _Product Log_ involves at least one _Change_, describing what and how changes. **ProductLog-Change is an embedded relation**, one ProductLog has a list of Changes. The value  of the Change is the new value set, and its type depends of the field. 

* If the _Product Log_ is a _Purchase_, it has to register how many items were bought. **ProductLog-Purchase is an embedded relation**, when a Product Log may have one and only one Purchase related. The total of the Purchase is also in cents. 

### Liking
* Each User can like many Products, and each Product may be liked by many Users. **This many-to-many relation is embedded in both entities**, so the Product has a array of users that liked it and each User has an Array of the products he likes. 
