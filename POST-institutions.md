### Description

Register a new institution. 

Permissions:

* Only Admin user can do this.

### Scope

> institutions:create

### URL

> POST https://localhost/v1/institutions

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

> curl -X POST "https://localhost/v1/institutions" -H "accept: application/json" -H "Authorization: Bearer YOUR_ACCESS_TOKEN" -H "Content-Type: application/json" -d "{\"type\":\"Institute of Scientific Research\",\"name\":\"NUTES/UEPB\",\"address\":\"Av. Juvêncio Arruda, S/N - Universitário, Campina Grande - PB, 58429-600\",\"latitude\":\"-7.2100766\",\"longitude\":\"-35.9175756\"}"

### Response body

- `201` Institution saved sucessfully.
    ```json
    {
      "id": "5db32dcabec1431c51ae15fc",
      "type": "Institute of Scientific Research",
      "name": "NUTES/UEPB",
      "address": "Av. Juvêncio Arruda, S/N - Universitário, Campina Grande - PB, 58429-600",
      "latitude": -7.2100766,
      "longitude": -35.9175756
    }
    ```

- `400` Validation errors
    - [Invalid JSON format](https://github.com/ocariot/api-gateway/wiki/Validation-errors#invalid-json-format)
        
    - [Missing fields](https://github.com/ocariot/api-gateway/wiki/Validation-errors#missing-fields)
        - Example
        ```json
        {
          "code": 400,
          "message": "Required fields were not provided...",
          "description": "name, type are required!"
        }
        ```
        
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

- `409` [Conflict Error](https://github.com/ocariot/api-gateway/wiki/Conflict-Error)

- `429` [Too Many Requests Error](https://github.com/ocariot/api-gateway/wiki/Too-Many-Requests-Error)

- `500` [Internal Server Error](https://github.com/ocariot/api-gateway/wiki/Internal-Server-Error)    
