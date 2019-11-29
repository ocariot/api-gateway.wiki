### Description

Updates a Child data. 

Permissions:

* Only Admin user can do this.

### Scope

> children:update

### URL

> PATCH https://localhost/v1/children/{child_id}

### Parameters

```
child_id: string (A 24-byte hex ID)
```

### Request body

```json
{
  "username": "NEW_CHILD",
  "gender": "male",
  "age": 11,
  "institution_id": "5a62be07de34500146d9c624"
}
```

### Curl example

> curl -X PATCH "https://localhost/v1/children/5a62be07de34500146d9c544" -H "accept: application/json" -H "Authorization: Bearer YOUR_ACCESS_TOKEN" -H "Content-Type: application/json" -d "{ \"username\": \"new_username\",}"

### Response body

- `200` Updated child data.
    ```json
    {
      "id": "5db1cf6c099ed31587a74cf4",
      "username": "NEW_CHILD",
      "institution_id": "5a62be07de34500146d9c624",
      "gender": "male",
      "age": 11
    }
    ```
    
- `400` Validation errors
    - [Invalid JSON format](https://github.com/ocariot/api-gateway/wiki/Validation-errors#invalid-json-format)
        
    - [Invalid child_id](https://github.com/ocariot/api-gateway/wiki/Validation-errors#invalid-id)
        
    - [Invalid institution_id](https://github.com/ocariot/api-gateway/wiki/Validation-errors#invalid-id)
     
    - [Unregistered institution](https://github.com/ocariot/api-gateway/wiki/Validation-errors#unregistered-institution)
        
    - [Empty field](https://github.com/ocariot/api-gateway/wiki/Validation-errors#empty-string)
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
        
    - Invalid gender
        ```json
        {
          "code": 400,
          "message": "One or more request fields are invalid...",
          "description": "The names of the allowed genders are: male, female."
        }
        ```
        
    - Invalid age
        ```json
        {
          "code": 400,
          "message": "One or more request fields are invalid...",
          "description": "Provided age is not a valid number!" || "Age cannot be less than or equal to zero!"
        }
        ```

- `401` [Unauthorized Error](https://github.com/ocariot/api-gateway/wiki/Unauthorized-Error)

- `403` [Permission Error](https://github.com/ocariot/api-gateway/wiki/Permission-Error)

- `404` [Not Found Error](https://github.com/ocariot/api-gateway/wiki/Not-Found-Error)

- `409` [Conflict Error](https://github.com/ocariot/api-gateway/wiki/Conflict-Error)

- `429` [Too Many Requests Error](https://github.com/ocariot/api-gateway/wiki/Too-Many-Requests-Error)
    
- `500` [Internal Server Error](https://github.com/ocariot/api-gateway/wiki/Internal-Server-Error) 
