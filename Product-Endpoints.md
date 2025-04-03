# Product Endpoints

## GET /api/products

**Description**  
Returns a paginated list of products. Supports filtering by category and sorting.

**Permissions Required**  
No authentication required (public endpoint).

**Query Parameters**

| Name        | Type   | Required | Description                              |
|-------------|--------|----------|------------------------------------------|
| `category`  | string | No       | Filter products by category name         |
| `orderBy`   | string | No       | Sort by a field (`price`, `title`) |
| `descending`| bool   | No       | Sort descending (default: `false`)       |
| `page`      | int    | No       | Page number (default: `1`)               |
| `pageSize`  | int    | No       | Number of items per page (default: `10`) |

**Response Example**

```json
{
  "success": true,
  "message": "Products retrieved successfully",
  "data": [
    {
      "id": 1,
      "title": "Blue Sneakers",
      "price": 59.99,
      "description": "Comfortable and stylish sneakers.",
      "category": "Footwear",
      "image": "https://example.com/img/shoes1.jpg",
      "rating": {
        "rate": 4.5,
        "count": 32
      }
    }
  ],
  "page": 1,
  "pageSize": 10,
  "totalCount": 35,
  "totalPages": 4
}
```

## PATCH /api/products/{productId}

**Description**  
Updates the specified fields of a product.

**Permissions Required**  
Authenticated   
Policy: `CanAccessDashboard`

**Request body**
```json
{
  "title": "string",
  "price": 0,
  "description": "string",
  "category": "string",
  "image": "string",
  "inventory": {
    "total": 2147483647,
    "available": 2147483647
  }
}
```

**Response example**   
```json
{
    "success": true,
    "message": "Product updated successfully.",
    "data": null
}
```

## DELETE /api/products/{productId}

**Description**  
Deletes the specified product.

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
    "message": "Product deleted successfully.",
    "data": null
}
```