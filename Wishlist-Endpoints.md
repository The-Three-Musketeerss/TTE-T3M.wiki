# Wishlist Endpoints

All wishlist endpoints require the user to be authenticated with the `ShopperOnly` policy.

**Permissions Required**  
Authenticated  
Policy: `ShopperOnly`   

## GET /api/user/wishlist

**Description**  
Returns the list of product IDs in the user's wishlist.

**Response example**    
```json
{
  "success": true,
  "message": "Wishlist retrieved successfully",
  "data": {
    "wishlist": [2, 5, 9]
  }
}
```

## POST /api/user/wishlist/add/{productId}

**Description**    
Adds a product to the authenticated user's wishlist.

**Response example**     
```json
{
  "success": true,
  "message": "Product added to wishlist"
}
```

## DELETE /api/user/wishlist/remove/{productId}

**Description**     
Removes a product from the authenticated user's wishlist.

**Response example**
```json
{
  "success": true,
  "message": "Product removed from wishlist"
}
```
