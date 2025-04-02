# Category Endpoints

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
