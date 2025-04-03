# Category Endpoints

## GET /api/categories

**Description**  
Retrieves all approved categories.

**Permissions Required**  
No authentication required (public endpoint).

**Response example**
```json
{
    "success": true,
    "message": "Categories retrieved successfully.",
    "data": [
        {
            "id": 1,
            "name": "men's clothing"
        },
        {
            "id": 2,
            "name": "jewelery"
        }
    ]
}
```

## POST /api/categories

**Description**  
Creates a new category.

**Permissions Required**  
Authenticated   
Policy: `CanAccessDashboard`
Role-based behavior:
- ADMIN: Creates immediately
- EMPLOYEE: Creates a pending job

**Request body**
```json
{
  "name": "New Category"
}
```

**Response example**   
```json
{
    "success": true,
    "message": "Category created successfully.",
    "data": {
        "id": 6,
        "name": "mobile"
    }
}
```

## PUT /api/categories/{categoryId}

**Description**  
Updates the name of an existing category.

**Permissions Required**  
Authenticated  
Policy: `CanAccessDashboard`

**Request body**
```json
{
  "name": "New Category Name"
}
```

**Response example**
```json
{
  "success": true,
  "message": "Category updated successfully"
}
```

## DELETE /api/categories/{categoryId}

**Description**    
Deletes a category if it has no associated products.
Admins delete directly. Employees trigger a deletion request (job).

**Permissions Required**    
Authenticated   
Policy: `CanAccessDashboard`
Role-based behavior:
- ADMIN: Deletes immediately
- EMPLOYEE: Creates a pending job

**Response example**   
```json
{
  "success": true,
  "message": "Category deleted successfully"
}
```
