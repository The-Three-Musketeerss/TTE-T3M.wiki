# Review Endpoints

## POST /api/products/{id}/reviews/add

**Description**  
Create the review of a product by the id (the rating must be between 0 and 5)

**Permissions Required**  
Authentication required.

**Request Example**
```json
{
  "rating": 5,
  "review": "Very nice"
}
```
**Response Example**
```json
{
    "success": true,
    "message": "Review added successfully.",
    "data": null
}
```

## GET /api/products/{id}/reviews

**Description**  
View all the review of a product by the id.

**Permissions Required**  
Authentication required.

**Request Example**

```json
{
    "success": true,
    "message": "",
    "data": [
        {
            "user": "user",
            "review": "Nice",
            "rating": 5
        }
    ]
}
```