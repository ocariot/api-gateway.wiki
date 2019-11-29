### Description

Register a new application. 

Permissions:

* Only Admin user can do this.

### Scope

> applications:create

### URL

> POST https://localhost/v1/applications

### Request body

```json
{
  "username": "APPBR01",
  "password": "mys3cr3tp4ss",
  "application_name": "Raspberry Pi 3 Model B+",
  "institution_id": "5a62be07de34500146d9c624"
}
```

### Curl example

> curl -X POST "https://localhost/v1/applications" -H "accept: application/json" -H "Authorization: Bearer YOUR_ACCESS_TOKEN" -H "Content-Type: application/json" -d "{\"username\":\"APPBR01\",\"password\":\"mys3cr3tp4ss\",\"application_name\":\"Raspberry Pi 3 Model B+\",\"institution_id\":\"5a62be07de34500146d9c624\"}"

### Response body

- `201` Application saved sucessfully.
    ```json
    {
      "id": "5db32930bec1431c51ae15fb",
      "username": "APPBR01",
      "institution_id": "5a62be07de34500146d9c624",
      "application_name": "Raspberry Pi 3 Model B+"
    }
    ```

- `400` Validation errors
    - [Invalid JSON format](https://github.com/ocariot/api-gateway/wiki/Validation-errors#invalid-json-format)
    
    - [Invalid institution id](https://github.com/ocariot/api-gateway/wiki/Validation-errors#invalid-id)
        
    - [Unregistered institution](https://github.com/ocariot/api-gateway/wiki/Validation-errors#unregistered-institution)
        
    - [Missing fields](https://github.com/ocariot/api-gateway/wiki/Validation-errors#missing-fields)
        - Example
        ```json
        {
          "code": 400,
          "message": "Required fields were not provided...",
          "description": "username, password, application_name are required!"
        }
        ```
        
    - [Empty string](https://github.com/ocariot/api-gateway/wiki/Validation-errors#empty-string)
        - Example
        ```json
        {
          "code": 400,
          "message": "One or more request fields are invalid...",
          "description": "username must have at least one character!"
        }
        ```
        
    - [Invalid string](https://github.com/ocariot/api-gateway/wiki/Validation-errors#invalid-string)
        - Example
        ```json
        {
          "code": 400,
          "message": "One or more request fields are invalid...",
          "description": "username must be a string!"
        }
        ```

- `401` [Unauthorized Error](https://github.com/ocariot/api-gateway/wiki/Unauthorized-Error)

- `403` [Permission Error](https://github.com/ocariot/api-gateway/wiki/Permission-Error)

- `409` [Conflict Error](https://github.com/ocariot/api-gateway/wiki/Conflict-Error)
    
- `429` [Too Many Requests Error](https://github.com/ocariot/api-gateway/wiki/Too-Many-Requests-Error)

- `500` [Internal Server Error](https://github.com/ocariot/api-gateway/wiki/Internal-Server-Error)
