### Description

Updates an educator data. 

Permissions:

* Admin user can update information of any Educator. 

* **Educators users can update only their own information.**

### Scope

> educators:update

### URL

> PATCH https://localhost/v1/educators/{educator_id}

### Parameters

```
educator_id: string (A 24-byte hex ID)
```

### Request body

```json
    {
      "username": "educator01",
      "institution_id": "5a62be07de34500146d9c624"
    }
```

### Curl example

> curl -X PATCH "https://localhost/v1/educators/5a62be07de34500146d9c544" -H "accept: application/json" -H "Authorization: Bearer YOUR_ACCESS_TOKEN" -H "Content-Type: application/json" -d "{\"username\":\"new_edu_username\"}"

### Response body

- `200` Updated educator data.
    ```json
    {
      "id": "5db2ef6bbec1431c51ae15f8",
      "username": "educator01",
      "institution_id": "5a62be07de34500146d9c624",
      "children_groups": [
        {
          "id": "5a11d7240f78690bf1d35ec1",
          "name": "Group One",
          "school_class": "4th Grade",
          "children": [
            {
              "id": "5a62be07de34500146d9c544",
              "username": "BR9999",
              "gender": "male",
              "age": 11,
              "institution_id": "5a62be07de34500146d9c624"
            }
          ]
        }
      ]
    }
    ```
    
- `400` Validation errors
    - [Invalid JSON format](https://github.com/ocariot/api-gateway/wiki/Validation-errors#invalid-json-format)
        
    - [Invalid educator_id](https://github.com/ocariot/api-gateway/wiki/Validation-errors#invalid-id)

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
