### Description

Updates a institution data. 

Permissions:

* Admin user can update data from any institution.
* **Educator and Health Professional users can update data only from the institution to which they belong.**

### Scope

> institutions:update

### URL

> PATCH https://localhost/v1/institutions/{institution_id}

### Parameters

```
institution_id: string (A 24-byte hex ID)
```

### Request body

```json
{
  "type": "Institute of Scientific Research",
  "name": "NUTES/UEPB",
  "address": "Av. Juvêncio Arruda, S/N - Universitário, Campina Grande - PB, 58429-600",
  "latitude": "-7.2100766",
  "longitude": "-35.9175756"
}
```

### Curl example

> curl -X PATCH "https://localhost/v1/institutions/5a62be07de34500146d9c544" -H "accept: application/json" -H "Authorization: Bearer YOUR_ACCESS_TOKEN" -H "Content-Type: application/json" -d "{\"name\":\"NUTES/UEPB\"}"

### Response body

- `200` Updated institution data.
    ```json
    {
      "id": "5db32dcabec1431c51ae15fc",
      "type": "Institute of Scientific Research",
      "name": "NUTES/UEPB",
      "address": "Av. Juvêncio Arruda, S/N - Universitário, Campina Grande - PB, 58429-600",
      "latitude": "-7.2100766",
      "longitude": "-35.9175756"
    }
    ```

- `400` Validation errors
    - [Invalid JSON format](https://github.com/ocariot/api-gateway/wiki/Validation-errors#invalid-json-format)
     
    - [Invalid institution id](https://github.com/ocariot/api-gateway/wiki/Validation-errors#invalid-id)
        
    - [Empty string](https://github.com/ocariot/api-gateway/wiki/Validation-errors#empty-string)
        - Example
        ```json
        {
          "code": 400,
          "message": "One or more request fields are invalid...",
          "description": "type must have at least one character!"
        }
        ```
        
    - [Invalid string](https://github.com/ocariot/api-gateway/wiki/Validation-errors#invalid-string)
        - Example
        ```json
        {
          "code": 400,
          "message": "One or more request fields are invalid...",
          "description": "type must be a string!"
        }
        ```

- `401` [Unauthorized Error](https://github.com/ocariot/api-gateway/wiki/Unauthorized-Error)

- `403` [Permission Error](https://github.com/ocariot/api-gateway/wiki/Permission-Error)

- `404` [Not Found Error](https://github.com/ocariot/api-gateway/wiki/Not-Found-Error)

- `409` [Conflict Error](https://github.com/ocariot/api-gateway/wiki/Conflict-Error)

- `429` [Too Many Requests Error](https://github.com/ocariot/api-gateway/wiki/Too-Many-Requests-Error)
    
- `500` [Internal Server Error](https://github.com/ocariot/api-gateway/wiki/Internal-Server-Error)
