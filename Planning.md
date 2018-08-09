## Part 1: Init project
- [x] Overall planning (this list)
- [x] Create Onedrive folder to store images and docs
- [x] Create repository (this repository)
- [x] Create Heroku app and integrate it with repository
- [x] Create MongoDB Atlas instance
- [x] Add pages to Github wiki
   
### 1.1 Code 
- [x] Feature InitProject:
   - [x] Create node project (Init Git Flow)
   - [x] Add packages (Express, Dotenv, Nodemon, Mongoose)
- [x] Feature TestRoutes
   - [x] Develop home route
   - [x] Develop test route
   - [x] Add Morgan
   - [x] Create Postman collection
   - [x] Create database dump
   - [x] Add README
- [x] Test deploy to Heroku

### 1.2 Wiki
- [x] About the project
- [x] Requirements
- [x] Planning (this page)
- [x] Technologies and packages
- [x] Installation guide
- [x] API references
- [x] Changelog

## Part 2: Design
- [x] Security strategy
- [x] Security DB model
- [x] API routes
- [x] Business DB model
- [x] Add pages to wiki
   - [x] Database models
   - [x] Security references
   - [x] API references

## Part 3: Code 
### 3.1 Security (v0.1.0)
- [x] Feature PrepareCode
   - [x] Add API versioning
- [x] Feature AddLogin
   - [x] Add security models
   - [x] Add jwt
   - [x] Add login route
   - [x] Add security middleware
   - [x] Add profile route
- [x] Feature TestSecurity
   - [x] Add a route per role to test security
- [x] Release
   - [x] Add DB dump
   - [x] Add Postman collection
   - [x] Adjust readme and code version
- [x] Adjust wiki: 
   - [x] API references
   - [x] Packages
   - [x] Changelog
   - [x] Planning
   - [x] Requirements

### 3.2 Product management (v0.2.0)
- [x] Feature CreateDeleteProduct
   - [x] Add business models
   - [x] Add product creation route
   - [x] Add product delete route
- [x] Feature UpdateProduct
   - [x] Add product update route
   - [x] Add product updates log
- [x] Feature GetProducts
   - [x] Add product list route (pagination, search by name)
   - [x] Modify product list route (expand info if admin)
   - [x] Adding product creation and delete to logs. 
- [x] Release
   - [x] Add DB dump
   - [x] Add Postman collection
   - [x] Adjust readme and code version
- [x] Adjust wiki: 
   - [x] API references
   - [x] Packages
   - [x] Changelog
   - [x] Planning
   - [x] Requirements

### 3.3 Shopping and liking (v1.0.0)
- [x] Feature Shopping
   - [x] Add shop creation route
   - [x] Add my shops route
- [x] Feature Liking
   - [x] Add like route
   - [x] Add unlike route
   - [x] Add my likes route
   - [x] Modify product list route (order by name or popularity)
- [x] Release
   - [ ] ~~Remove test routes~~
   - [x] Add DB dump
   - [x] Add Postman collection
   - [x] Adjust readme and code version
- [x] Adjust wiki: 
   - [x] API references
   - [x] Packages
   - [x] Changelog
   - [x] Planning
   - [x] Requirements

## Front end Demo
- [ ] Add front-end folder and init Angular project
- [ ] Code Angular project 
   - [ ] Get products (paginated)
   - [ ] Search product by name

## Future changes (ToDo list, improves in API v1)
* Add files structure to wiki
* Route to get log of the shopping (for admin)
* Route to get log of products changes (for admin)
* Superadmin (users management) 
* Add more get options. 