### Description

Retrieves a body fat measurement data associated with a Child.

Permissions:

* **Admin and Application users can list any Body Fat of any Child.**

* **A Child can list any Body Fat as long as it is yours.**

* **An Educator as well as a Health Professional can list any Body Fat of any Child as long as the latter belongs to one of their groups.**

* **A Family user can list any Body Fat of any Child associated with it.**

### Scope

> measurements:read

### URL

> GET https://localhost/v1/children/{child_id}/bodyfats/{bodyfat_id}

### Parameters

```
child_id: string (A 24-byte hex ID)
bodyfat_id: string (A 24-byte hex ID)
```

### Curl example

> curl -X GET "https://localhost/v1/children/5a62be07d6f33400146c9b61/bodyfats/5c5277b8004ce629c1eef323" -H "accept: application/json" -H "Authorization: Bearer YOUR_ACCESS_TOKEN"

### Response body

- `200` Successful requisition.
    ```json
    {
      "id": "5a62be07de34500146d9c544",
      "timestamp": "2019-06-20T14:40:00Z",
      "value": 20.7,
      "unit": "%",
      "child_id": "5a62be07de34500146d9c544"
    }
    ```
    
- `400` Validation errors
    - [Invalid child id](https://github.com/ocariot/api-gateway/wiki/Validation-errors#invalid-id)
    - [Invalid bodyfat id](https://github.com/ocariot/api-gateway/wiki/Validation-errors#invalid-id)
    - [Child does not exist](https://github.com/ocariot/api-gateway/wiki/Validation-errors#child-does-not-exist)

- `401` [Unauthorized Error](https://github.com/ocariot/api-gateway/wiki/Unauthorized-Error)

- `403` [Permission Error](https://github.com/ocariot/api-gateway/wiki/Permission-Error)

- `404` [Not Found Error](https://github.com/ocariot/api-gateway/wiki/Not-Found-Error)

- `429` [Too Many Requests Error](https://github.com/ocariot/api-gateway/wiki/Too-Many-Requests-Error)
    
- `500` [Internal Server Error](https://github.com/ocariot/api-gateway/wiki/Internal-Server-Error)
