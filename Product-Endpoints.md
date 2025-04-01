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