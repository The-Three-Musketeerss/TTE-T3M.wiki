# Product Endpoints
## POST /api/products

**Description**  
Create a new product. If the logged-in user is an employee, the product will be marked as pending and must be approved by a superadmin (via jobs).

**Permissions Required**  
Authentication required.

**Request Example**

```json
{
  "title": "name",
  "price": 1000,
  "description": "description",
  "category": "women's clothing",
  "image": "string",
  "inventory": {
    "total": 100,
    "available": 100
  }
}
```

**Response Example**

```json
{
    "success": true,
    "message": "Product created successfully.",
    "data": {
        "id": 0,
        "Title": "Name."
    }
}
```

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
## GET /api/products/{id}

**Description**  
Returns specific product by the ID.

**Permissions Required**  
No authentication required (public endpoint).

**Response body**
```json
{
    "success": true,
    "message": "",
    "data": {
        "id": 1,
        "title": "updated",
        "price": 109.95000000000000000000000000,
        "description": "Your perfect pack for everyday use and walks in the forest. Stash your laptop (up to 15 inches) in the padded sleeve, your everyday",
        "category": null,
        "image": "https://fakestoreapi.com/img/81fPKd-2AYL._AC_SL1500_.jpg",
        "rating": {
            "rate": 0,
            "count": 0
        },
        "inventory": {
            "total": 100,
            "available": 100
        }
    }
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