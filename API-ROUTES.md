# API Documentation
## User Authentication/Authorization
### Sign-up a User
Creates a new user, logs them in as the current user, and returns the current users information.
- Request
	- Method: Post
	- URL: /api/auth/signup
	- Headers: 
		- Content-Type: application/json
	-  Body:
	```
	{
		"email":  "TesterMcTesty@gmail.com",
		"first_name":  "Tester",
		"last_name":  "McTesty",
		"bio":  "I'm a test bio",
		"profile_pic":  "http://testURL.com",
		"password":  "password"
	}
	```
- Successful Response
	- Status Code: 200
	- Headers:
		- Content-Type: application/json
	- Body:
```
{
  "id": 14,
  "bio": "I'm a test bio",
  "email": "TesterMcTesty@gmail.com",
  "first_name": "Tester",
  "last_name": "McTesty",
  "profile_pic": "http://testURL.com"
}
```
- Error Response: Email already in use
	- Status Code: 401
	- Headers
		- Content-Type: application/json
	- Body:
```
{
  "email": [
    "Email address is already in use."
  ]
}
```

- Error Response: Body validation Errors
	- Status Code: 401
	- Headers
		- Content-Type: application/json
	- Body
```
{
  "bio": [
    "This field is required."
  ],
  "email": [
    "This field is required."
  ],
  "first_name": [
    "This field is required."
  ],
  "last_name": [
    "This field is required."
  ],
  "password": [
    "This field is required."
  ],
  "profile_pic": [
    "This field is required."
  ]
}

```
### Log-in a User
Logs in a User when provided with valid credentials and returns the users information
 - Request
	 - Method: POST
	 - URL: /api/auth/login
	 - Headers: 
		 - Content-Type: application/json
	 - Body:
	``` 
	{
		"email": "TesterMcTesty@gmail.com,
		"password": "password"
	}
	```
- Successful Response
	- Status Code: 200
	- Headers: 
		- Content-Type: application/json
	- Body
```
{
	"id":  14,
	"bio":  "I'm a test bio",
	"email":  "TesterMcTesty@gmail.com",
	"first_name":  "Tester",
	"last_name":  "McTesty",
	"profile_pic":  "http://testURL.com"
}
```
- Error Response: Body Validation Errors
- Status Code: 401
- Headers:
	- Content-Type: application/json
- Body
```
 {
	"email":  [
			"This field is required."
	],
	"password":  [
			"This field is required."
	]
}
```
- Error Response: Invalid email
	- Status Code: 401
	- Headers:
		- Content-Type: application/json
	- Body:
```
{
	"email":  "TesterMcTestyy@gmail.com",
	"password":  "wrongPassword"
}
```
- Error Response: Invalid Password
	- Status Code: 401
	- Headers:
		- Content-Type: application/json
	- Body:
```
{
	"password":  [
		"Password was incorrect."
	]
}
```
### Log-out a User
Logs out the current user and returns a logout message
- Request
	 - Method: GET
	 - URL: /api/auth/logout
- Successful Response
	- Status Code: 200
	- Body:
```
{
	"message":  "User logged out"
}
```

### Authenticate a User
Authenticates the current user with valid credentials and returns the current user's information.
- Request
	- Method: GET
	- URL: /api/auth
- Successful Response
	- Status Code: 200
	- Headers: 
		- Content-Type: application/json
	- Body
```
{
	"bio":  "I'm a test bio",
	"email":  "TesterMcTesty@gmail.com",
	"first_name":  "Tester",
	"id":  14,
	"last_name":  "McTesty",
	"profile_pic":  "http://testURL.com"
}
```
- Error Response: Invalid User
	-    Status Code: 401
	-   Headers:
	    -   Content-Type: application/json
	-   Body:
```
{
	"errors":  {
		"message":  "Unauthorized"
	}
}
```