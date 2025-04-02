# Auth Endpoints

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
