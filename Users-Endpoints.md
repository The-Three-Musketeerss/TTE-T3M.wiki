# User Endpoints

## GET /api/user

**Description**  
Retrieves all users.

**Permissions Required**  
Requires authentication with the `AdminOnly` policy

**Response Example**

```json
{
    "success": true,
    "message": "Users retrieved successfully",
    "data": [
        {
            "id": 1,
            "userName": "USER",
            "email": "user@email.com",
            "name": "user",
            "password": "$2b$10$opTRBGPWNxPgNiIH9q8DQefYT4Ng65b47mOsMU.Gt2FllakOKKBNy",
            "role": "Admin"
        },
        {
            "id": 2,
            "userName": "User",
            "email": "user2@email.com",
            "name": "user2",
            "password": "$2b$10$opTRBGPWNxPgNiIH9q8DQefYT4Ng65b47mOsMU.Gt2FllaJDKNE3D",
            "role": "Shopper"
        }
       ]
}
```


## PUT /api/user/{username}

**Description**  
Modify any attributes of a user as SuperAdmin.

**Permissions Required**  
Authentication required (SuperAdmin).

**Query Parameters**

| Name        | Type   | Required | Description                              |
|-------------|--------|----------|------------------------------------------|
| `username`  | string | Yes      | Search the user by the Username          |


**Request Example**

```json
{
  "name": "shopper",
  "email": "shopper@gmail.co",
  "password": "123"
}
```

**Response Example**

```json
{
  "success": true,
  "message": "User username has been updated successfully.",
  "data": null
}
```

## DELETE /api/user/{username}

**Description**  
Delete a user as SuperAdmin.

**Permissions Required**  
Authentication required (SuperAdmin).

**Request Example**
```json
[
  "Shopper","shopper2",...
]
```

**Response Example**
```json
{
    "success": true,
    "message": "Users deleted successfully.",
    "data": null
}
```
