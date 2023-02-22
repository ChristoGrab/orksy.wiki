# User Authentication

## Login a user

Logs in a user and returns the user's information
### Request
- Method: Post
- URL: /api/auth/login
- Body:
```json
{
  "email": "test@mail.com",
  "password": "testpassword"
}
```

### Success Response
  - Status Code: 200
  - Body: 
```json
{ 
  "email": "test@mail.com", 
  "id": 1, 
  "username": "TestUser" 
}
```

### Error Response: Invalid Credentials
 - Status Code: 401
 - Body: 
```json
{ 
  "errors": "Yer kredentials were wrong. Are you a humie spy?" 
}
```

### Error Response: Body Validation Errors
- Status Code: 401
- Body: 
```json
{ 
  "errors": 
    ["Yer password is required", "Yer email is required"] 
}
```

## Sign Up a New User

Creates a new User and logs them in.

### Request
- Method: POST
- URL: /api/auth/signup
- Body: 
```json 
{ 
  "username": "OrksyUser", 
  "email": "user@mail.com", 
  "password": "somePassword" 
}
```

### Success Response
- Status Code: 200
- Body: 
```json
{ 
  "email": "user@mail.com", 
  "id": 1, 
  "username": "OrksyUser" 
}
```

### Error Response: Body Validation Errors
- Status Code: 401
- Body: 
```json
{ 
  "errors": [ "Username is required", "Email is required" ] 
}
```
