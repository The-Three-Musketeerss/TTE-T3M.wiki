# Cart Endpoints

All endpoints below are for authenticated users with the `ShopperOnly` policy.

**Permissions Required**  
Requires authentication with the `ShopperOnly` policy

## GET /api/cart

**Description**  
Returns the current state of the authenticated user's cart, including applied coupon and totals.

**Response example**
```json
{
  "success": true,
  "message": "Cart retrieved successfully",
  "data": {
    "userId": 1,
    "shoppingCart": [
      {
        "productId": 2,
        "quantity": 3
      }
    ],
    "couponApplied": {
      "code": "SAVE10",
      "discount": 10.0
    },
    "totalBeforeDiscount": 30000,
    "totalAfterDiscount": 27000,
    "shippingCost": 5000,
    "finalTotal": 32000
  }
}   
```

## POST /api/cart

**Description**   
Adds a product to the cart or updates its quantity.

**Request body**    
``` json
{
  "productId": 2,
  "quantity": 3
}
```

**Response Example**    
``` json
{
  "success": true,
  "message": "Cart item added successfully"
}
```

## DELETE /api/cart/{productId}

**Description**   
Removes a product from the user's cart.

**Response example**
``` json
{
  "success": true,
  "message": "Cart item removed successfully"
}
```

## POST /api/cart/coupon

**Description**     
Applies a discount coupon to the user's cart.

**Request body**    
``` json
{
  "code": "SAVE10"
}
```

**Response example**   
``` json
{
  "success": true,
  "message": "Coupon applied successfully"
}
```





