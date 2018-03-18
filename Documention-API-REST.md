BRUGERE Léo, GARDIN Kélian, GIRALT Benjamin, HANOTEL Guillaume


# API Rest Documentation OLCorp

This API provides a suite of URLs to manage Active Directory entities.
You can create, modify and delete an entity according to its membership in another entity.


|URL|Method|Action|
|--|--|--|
|/organizationunits|GET|List Organization Units|
|/groups|GET|List Groups|
|/users|GET|List Users|		
|/organizationunits|POST|Create Organization Unit|								
|/organizationunits/:id|PUT|Modify Organization Unit|	
|/organizationunits/:id|DELETE|Delete Organization Unit|
|/organizationunits/:id/groups|POST|Create a group by choosing its Organization Unit|
|/groups/:id|PUT|Modify a group|
|/groups/:id|DELETE|Delete a group|
|/organizationunits/:id/groups/:id/users|POST|Create a user by choosing its group and Organization Unit|
|/users/:id|PUT|Modify a user|
|/users/:id |DELETE|Delete a user|
|/groups/:id/users/id|PUT|Add an existing user to a group
|/groups/:id/users/id|DELETE|Remove an existing user from a group




## List Organization Units

- **URL**
	`/organizationunits`	

- **Method**
  `GET` 
  
- **URL Params**
   None

- **Data Params**
  None
  
- **Success Response:**

	 - **Code:** 200 
     - **Content:** 
				
     			[
					{
						"id": 1,
						"name": "OUTest1"
				    },
				    {
					    "id": 2,
						"name": "OUTest2"
				    }
				]
				 
				   


- **Error Response:**


  	 - **Code:** 404 NOT FOUND
     - **Content:** `"The requested resource is not available."`



## List Groups

- **URL**
	`/groups`	

- **Method**
  `GET` 
  
- **URL Params**
   None

- **Data Params**
  None
  
- **Success Response:**

	 - **Code:** 200 
     - **Content:** 

     			[
					{
						"id": 1,
						"name": "GroupTest1"
				    },
				    {
					    "id": 2,
						"name": "GroupTest2"
				    }
				]
				 
 
- **Error Response:**

  	 - **Code:** 404 NOT FOUND
     - **Content:** `{ error : "The requested resource is not available." }`


## List Users

- **URL**
	`/groups`	

- **Method**
  `GET` 
  
- **URL Params**
   None

- **Data Params**
  None
  
- **Success Response:**

	 - **Code:** 200 
     - **Content:** 

				[
					{
						"id": 1,
						"name": "Administrateur",
						"firstname": "JeanMichel",
						"lastname": "Doudoux",
						"mail": "toto@orange.fr",
						"telephone": "0674165842"
				    },
				    {
					    "id": 2,
						"name": "Invite",
						"firstname": "Pierre",
						"lastname": "Cardin",
						"mail": "titi@orange.fr",
						"telephone": "0641458842"
				    }
				]
				 
 
- **Error Response:**

  	 - **Code:** 404 NOT FOUND
     - **Content:** `{ error : "The requested resource is not available." }`


## Create Organization Unit

- **URL**
	`/organizationunits`	

- **Method**
  `POST` 
  
- **URL Params**
   None

- **Data Params**
  
				    {
						"name": "OUTest3"
				    }
  
- **Success Response:**

	 - **Code:** 200 
     - **Content:** 

     			[
					{
						"id": 3,
						"name": "OUTest3"
				    }
				]
				 
 
- **Error Response:**

  	 - **Code:** 400 Bad Request
     - **Content:** `{ error : "The request sent by the client was syntactically incorrect" }`



## Modify Organization Unit

- **URL**
	`/organizationunits/:id`	

- **Method**
  `PUT` 
  
- **URL Params**
   
   **Required:**

	`id=[integer]`

- **Data Params**
  
				    {
						"name": "OUTestChange"
				    }
  
- **Success Response:**

	 - **Code:** 200 
     - **Content:** 

     			[
					{
						"id": 3,
						"name": "OUTestChange"
				    }
				]
				 
 
- **Error Response:**

  	 - **Code:** 400 Bad Request
     - **Content:** `{ error : "The request sent by the client was syntactically incorrect" }`
     - **Code:** 404 NOT FOUND
     - **Content:** `{ error : "The requested resource is not available." }`


## Delete Organization Unit

- **URL**
	`/organizationunits/:id`	

- **Method**
  `DELETE` 
  
- **URL Params**
   
   **Required:**

	`id=[integer]`

- **Data Params**
	None
  
- **Success Response:**

	 - **Code:** 200 
     - **Content:** 
			None
     		
				 
 
- **Error Response:**

  	 - **Code:** 400 Bad Request
     - **Content:** `{ error : "The request sent by the client was syntactically incorrect" }`
     - **Code:** 404 NOT FOUND
     - **Content:** `{ error : "The requested resource is not available." }`



## Create a group by choosing its Organization Unit

- **URL**
	`/organizationunits/:id/groups`	

- **Method**
  `POST` 
  
- **URL Params**
   None

- **Data Params**
  
				    {
						"name": "GroupName"
				    }
  
- **Success Response:**

	 - **Code:** 200 
     - **Content:** 

     			[
					{
						"id": 4,
						"name": "GroupName"
				    }
				]
				 
 
- **Error Response:**

  	 - **Code:** 400 Bad Request
     - **Content:** `{ error : "The request sent by the client was syntactically incorrect" }`



## Modify a group by choosing its Organization Unit

- **URL**
	`/organizationunits/:id/groups/:id`	

- **Method**
  `PUT` 
  
- **URL Params**
   
   **Required:**

	`id=[integer]`

- **Data Params**
  
				    {
						"name": "GroupNameChange"
				    }
  
- **Success Response:**

	 - **Code:** 200 
     - **Content:** 

     			[
					{
						"id": 4,
						"name": "GroupNameChange"
				    }
				]
				 
 
- **Error Response:**

  	 - **Code:** 400 Bad Request
     - **Content:** `{ error : "The request sent by the client was syntactically incorrect" }`
     - **Code:** 404 NOT FOUND
     - **Content:** `{ error : "The requested resource is not available." }`


## Delete a group by choosing its Organization Unit

- **URL**
	`/organizationunits/:id/groups/:id`	

- **Method**
  `DELETE` 
  
- **URL Params**
   
   **Required:**

	`id=[integer]`

- **Data Params**
	None
  
- **Success Response:**

	 - **Code:** 200 
     - **Content:** 
			None
     		
				 
 
- **Error Response:**

  	 - **Code:** 400 Bad Request
     - **Content:** `{ error : "The request sent by the client was syntactically incorrect" }`
     - **Code:** 404 NOT FOUND
     - **Content:** `{ error : "The requested resource is not available." }`


## Delete a group 

- **URL**
	`/groups/:id`	

- **Method**
  `DELETE` 
  
- **URL Params**
   
   **Required:**

	`id=[integer]`

- **Data Params**
	None
  
- **Success Response:**

	 - **Code:** 200 
     - **Content:** 
			None			 
 
- **Error Response:**

     - **Code:** 404 NOT FOUND
     - **Content:** `{ error : "The requested resource is not available." }`


## Create a user by choosing its group and Organization Unit

- **URL**
	`/organizationunits/:id/groups/:id/users`	

- **Method**
  `POST` 
  
- **URL Params**

     **Required:**

	`id=[integer]`

- **Data Params**
				   				
					{
						"name": "Administrateur",
						"firstname": "JeanMichel",
						"lastname": "Doudoux",
						"mail": "toto@orange.fr",
						"telephone": "0674165842"
				    }
  
- **Success Response:**

	 - **Code:** 200 
     - **Content:** 

     			[
					{
						"id": 4,
						"name": "Administrateur",
						"firstname": "JeanMichel",
						"lastname": "Doudoux",
						"mail": "toto@orange.fr",
						"telephone": "0674165842"
				    }
				]
				 
 
- **Error Response:**

  	 - **Code:** 400 Bad Request
     - **Content:** `{ error : "The request sent by the client was syntactically incorrect" }`



## Modify a user by choosing its group and Organization Unit

- **URL**
	`/organizationunits/:id/groups/:id/users/:id`	

- **Method**
  `PUT` 
  
- **URL Params**
   
   **Required:**

	`id=[integer]`

- **Data Params**
  
				    {
						"name": "Administrateur",
						"firstname": "JeanMichel",
						"lastname": "Doudoux",
						"mail": "titi@orange.fr",
						"telephone": "0674165842"
				    }
  
- **Success Response:**

	 - **Code:** 200 
     - **Content:** 

     			[
					{
						"id": 4,
						"name": "Administrateur",
						"firstname": "JeanMichel",
						"lastname": "Doudoux",
						"mail": "titi@orange.fr",
						"telephone": "0674165842"
				    }
				]
				 
 
- **Error Response:**

  	 - **Code:** 400 Bad Request
     - **Content:** `{ error : "The request sent by the client was syntactically incorrect" }`
     - **Code:** 404 NOT FOUND
     - **Content:** `{ error : "The requested resource is not available." }`


## Delete a user by choosing its group and Organization Unit

- **URL**
	`/organizationunits/:id/groups/:id/users/:id`	

- **Method**
  `DELETE` 
  
- **URL Params**
   
   **Required:**

	`id=[integer]`

- **Data Params**
	None
  
- **Success Response:**

	 - **Code:** 200 
     - **Content:** 
			None
     		
				 
 
- **Error Response:**
     - **Code:** 404 NOT FOUND
     - **Content:** `{ error : "The requested resource is not available." }`




## Delete a user 

- **URL**
	`/users/:id`	

- **Method**
  `DELETE` 
  
- **URL Params**
   
   **Required:**

	`id=[integer]`

- **Data Params**
	None
  
- **Success Response:**

	 - **Code:** 200 
     - **Content:** 
			None			 
 
- **Error Response:**

     - **Code:** 404 NOT FOUND
     - **Content:** `{ error : "The requested resource is not available." }`


## Add an existing user to a group

- **URL**
	`/groups/:id/users/id`	

- **Method**
  `PUT` 
  
- **URL Params**
   
   **Required:**

	`id=[integer]`

- **Data Params**
				  None
				  
- **Success Response:**

	 - **Code:** 200 
     - **Content:** 
			None			 
 
- **Error Response:**

     - **Code:** 404 NOT FOUND
     - **Content:** `{ error : "The requested resource is not available." }`


## Remove an existing user to a group

- **URL**
	`/groups/:id/users/id`	

- **Method**
  `DELETE` 
  
- **URL Params**
   
   **Required:**

	`id=[integer]`

- **Data Params**
				  None
				  
- **Success Response:**

	 - **Code:** 200 
     - **Content:** 
			None			 
 
- **Error Response:**

     - **Code:** 404 NOT FOUND
     - **Content:** `{ error : "The requested resource is not available." }`