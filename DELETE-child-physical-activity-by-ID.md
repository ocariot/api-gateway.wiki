### Description

Deletes a physical activity data associated with a Child.

Permissions:

* **An Application can delete any physical activity of any Child.**

* **An Educator can delete any physical activity of any Child as long as the Child belongs to one of their groups.**

* **A Family user can delete any physical activity of any Child associated with it.**

### Scope

> physicalactivities:delete

### URL

> DELETE https://localhost/v1/children/{child_id}/physicalactivities/{physicalactivity_id}

### Parameters

```
child_id: string (A 24-byte hex ID)
physicalactivity_id: string (A 24-byte hex ID)
```

### Curl example

> curl -X DELETE "https://localhost/v1/children/5a62be07d6f33400146c9b61/physicalactivities/5c5277b8004ce629c1eef323" -H "accept: */*" -H "Authorization: Bearer YOUR_ACCESS_TOKEN"

### Response body

- `204` Operation performed successfully. There is no data to be returned.
    
- `400` Validation errors
    - [Invalid child id](https://github.com/ocariot/api-gateway/wiki/Validation-errors#invalid-id)
    - [Invalid physical activity id](https://github.com/ocariot/api-gateway/wiki/Validation-errors#invalid-id)
    - [Child does not exist](https://github.com/ocariot/api-gateway/wiki/Validation-errors#child-does-not-exist)

- `401` [Unauthorized Error](https://github.com/ocariot/api-gateway/wiki/Unauthorized-Error)

- `403` [Permission Error](https://github.com/ocariot/api-gateway/wiki/Permission-Error)

- `429` [Too Many Requests Error](https://github.com/ocariot/api-gateway/wiki/Too-Many-Requests-Error)
    
- `500` [Internal Server Error](https://github.com/ocariot/api-gateway/wiki/Internal-Server-Error)
