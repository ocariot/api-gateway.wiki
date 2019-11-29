### Description

Updates an application data. 

Permissions:

* Only Admin user can do this.

### Scope

> applications:update

### URL

> PATCH https://localhost/v1/applications/{application_id}

### Parameters

```
application_id: string (A 24-byte hex ID)
```

### Request body

```json
{
  "username": "NEW_APP",
  "application_name": "Raspberry Pi 2 Model B+",
  "institution_id": "5db05279fcfefe5c3de20497"
}
```

### Curl example

> curl -X PATCH "https://localhost/v1/applications/5a62be07de34500146d9c544" -H "accept: application/json" -H "Authorization: Bearer YOUR_ACCESS_TOKEN" -H "Content-Type: application/json" -d "{\"username\":\"new_app_username\"}"

### Response body

- `200` Updated application data.
    ```json
    {
      "id": "5db32930bec1431c51ae15fb",
      "username": "NEW_APP",
      "institution_id": "5db05279fcfefe5c3de20497",
      "application_name": "Raspberry Pi 2 Model B+"
    }
    ```
    
- `400` Validation errors
    - [Invalid JSON format](https://github.com/ocariot/api-gateway/wiki/Validation-errors#invalid-json-format)
        
    - [Invalid application_id](https://github.com/ocariot/api-gateway/wiki/Validation-errors#invalid-id)
        
    - [Invalid institution_id](https://github.com/ocariot/api-gateway/wiki/Validation-errors#invalid-id)
     
    - [Unregistered institution](https://github.com/ocariot/api-gateway/wiki/Validation-errors#unregistered-institution)
        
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

    - [There is an attempt to update the password](https://github.com/ocariot/api-gateway/wiki/Validation-errors#attempting-to-update-password-on-wrong-route)

- `401` [Unauthorized Error](https://github.com/ocariot/api-gateway/wiki/Unauthorized-Error)

- `403` [Permission Error](https://github.com/ocariot/api-gateway/wiki/Permission-Error)

- `404` [Not Found Error](https://github.com/ocariot/api-gateway/wiki/Not-Found-Error)

- `409` [Conflict Error](https://github.com/ocariot/api-gateway/wiki/Conflict-Error)

- `429` [Too Many Requests Error](https://github.com/ocariot/api-gateway/wiki/Too-Many-Requests-Error)
    
- `500` [Internal Server Error](https://github.com/ocariot/api-gateway/wiki/Internal-Server-Error)
