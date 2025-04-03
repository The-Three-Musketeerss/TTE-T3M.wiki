# Auth Endpoints

## POST /api/auth/signup
**Description**  
Register a shopper in the DB with auto assigned role (shopper ID=3)

**Permissions Required**  
No authentication required (public endpoint).

**Request body**
```json
{ 
  "email": "example@gmailcom", 
  "username": "name", 
  "password": "password", 
  "security_question": 0, 
  "security_answer": "answer" 
}
```
**Response example**
```json
{
    "success": true,
    "message": "User registered successfully",
    "data": {
        "id": 0,
        "userName": "username",
        "name": "Shopper",
        "email": "user@gmail.com",
        "roleId": 3
    }
}
```
## POST /api/auth/login

**Description**  
Authenticates a user and returns a JWT token upon successful login.

**Permissions Required**  
No authentication required (public endpoint).

**Request body**
```json
{
  "email": "user@example.com",
  "password": "securePassword123"
}
```

**Response example**
```json
{
  "success": true,
  "message": "Login successful",
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6...",
    "username": "john_doe",
    "email": "user@example.com"
  }
}
```

## POST /api/auth/admin

**Description**  
Register a employee in the DB with auto assigned role (employee ID=2)

**Permissions Required**  
Requires authentication with the `AdminOnly` policy

**Request body**
```json
{
  "name": "example",
  "userName": "exampleUsername",
  "email": "example@gmail.com",
  "password": "securepassword123"
}
```

**Response example**
```json
{
    "success": true,
    "message": "User registered successfully",
    "data": {
        "id": 7,
        "userName": "trial",
        "email": "exampleEmployee@gmail.com",
        "role": "Employee"
    }
}
```
