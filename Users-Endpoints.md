# User Endpoints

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
