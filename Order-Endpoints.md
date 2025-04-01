# Order Endpoints

## POST /api/orders

**Description**  
Creates an order from the authenticated user's cart. It validates product availability; updates inventory and clears the cart after order creation.

**Permissions Required**  
Requires authentication with the `ShopperOnly` policy.

**Request**  
No body is required. The `userId` is extracted from the JWT token.

**Response example**
```json
{
  "success": true,
  "message": "Order created successfully",
  "data": 123
}
```

## GET /api/orders

**Description**  
Returns all orders placed by the authenticated user, including items in each order.

**Permissions Required**  
Requires authentication with the `ShopperOnly` policy.

**Response Example**
```json
{
  "success": true,
  "message": "Orders retrieved successfully.",
  "data": [
    {
      "id": 5,
      "userId": 4,
      "couponId": null,
      "totalBeforeDiscount": 10885.05,
      "totalAfterDiscount": 10885.05,
      "shippingCost": 0,
      "finalTotal": 10885.05,
      "status": "Approved",
      "createdAt": "2025-03-31T15:11:10.379121",
      "orderItems": [
        {
          "productId": 1,
          "quantity": 99,
          "price": 109.95
        }
      ]
    },
    {
      "id": 6,
      "userId": 4,
      "couponId": null,
      "totalBeforeDiscount": 109.95,
      "totalAfterDiscount": 109.95,
      "shippingCost": 0,
      "finalTotal": 109.95,
      "status": "Approved",
      "createdAt": "2025-03-31T15:12:34.042673",
      "orderItems": [
        {
          "productId": 1,
          "quantity": 1,
          "price": 109.95
        }
      ]
    }
  ]
}
```
