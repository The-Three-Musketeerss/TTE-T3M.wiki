# Coupon Endpoints

All endpoints below are restricted to admin users only.

**Permissions Required**  
Requires authentication with the `AdminOnly` policy

## POST /api/coupons

**Description**   
Creates a new discount coupon.

**Request Body**

```json
{
  "code": "SAVE10",
  "discount": 10.0
}
```

**Response Example**
```json
{
  "success": true,
  "message": "Coupon created successfully"
}
```

## PUT /api/coupons/{id}

**Description**   
Updates an existing coupon with the given ID.

**Request body**  
``` json
{
  "code": "NEWCODE",
  "discount": 15.5
}
```

**Response example**  
``` json
{
  "success": true,
  "message": "Coupon updated successfully"
}
```

## DELETE /api/coupons/{id}   

 **Description**     
Deletes the coupon with the given ID.

**Response example**   
``` json  
{
  "success": true,
  "message": "Coupon deleted successfully"
}
```

## GET /api/coupons  

**Description**    
Returns a list of all coupons.

**Response example**   
```json
{
  "success": true,
  "message": "Coupons retrieved successfully",
  "data": [
    {
      "id": 1,
      "code": "SAVE10",
      "discount": 10.0
    },
    {
      "id": 2,
      "code": "OFF25",
      "discount": 25.0
    }
  ]
}
```




