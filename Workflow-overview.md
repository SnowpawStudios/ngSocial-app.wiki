# WORKFLOW
### Project setup
* Create new project (dotnet new xxx) or via visual studio tools
* Install EF packages (see Entity Framework) - 
### Create Models
* Create Model folder
* Create Model class in model folder
* Create Data folder in root
* Create DataContext class in Data folder
* Configure file: note the name of the db set variable is usually the pluralized form of the class it represents. (see Entity Framework)

### DB setup
* Set up connection string in appsettings.json
* Register in Program.cs
* Run migration commands:  
`dotnet ef migrations add InitialCreate`  
`dotnet ef database update`

### Create API controllers
* make constructor - inject DataContext context as constructor parameter
* create private context field
* Add endpoints  

* Run app and Test API endpoints with postman or swagger (dotnet watch run)

### Source control
* Save to source control:  
`git status`    
`git init`   
`dotnet new gitignore`  
* exclude appsettings.json file (add to git ignore)  
(see Git page for rest of workflow)

### Client Setup
Set up walking skeleton for Angular app  
	install Angular (see Angular section)  
	create new angular app (ng new my-app)  

### CORS Policy
Set up CORS policy in API  
	-see CORS page  

### Self-signed cert
Finish the Angular client walking skeleton, setup a self signed certificate using openssl (see certs folder in DOTNET folder for generation script and instructions)

### Authentication
Set up authentication in the API   
	Add to User model  

`public byte[] PasswordHash { get; set; }`  
`public byte[] PasswordSalt { get; set; }`  
	
* Migrate  
	`dotnot ef migrations add UserPasswordAdded`  
	`dotnet ef database update`  

* Create login/register controller



