# Job Endpoints

## POST /api/reviewJob/{id}

**Description**  
As SuperAdmin you can review the pending jobs(approve - decline are the only actions)

**Permissions Required**  
Authentication required.

**Request Example**
```json
{
  "action": "approve"
}
```
**Response Example**
```json
{
    "success": true,
    "message": "Job approved successfully.",
    "data": null
}
```

## GET /api/jobs

**Description**  
As SuperAdmin you can view all the pending jobs.

**Permissions Required**  
Authentication required.

**Response Example**
```json
{
    "success": true,
    "message": "Jobs pending",
    "data": [
        {
            "type": "product",
            "id": 21,
            "operation": "create"
        }
    ]
}
```