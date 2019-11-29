### Description

Updates a family data. 

Permissions:

* Admin User can update information of any Family user. 

* **Families users can update only their own information.**

### Scope

> families:update

### URL

> PATCH https://localhost/v1/families/{family_id}

### Parameters

```
family_id: string (A 24-byte hex ID)
```

### Request body

```json
{
  "username": "family01",
  "children": [
    "5a62be07de34500146d9c544"
  ],
  "institution_id": "5a62be07de34500146d9c544"
}
```

### Curl example

> curl -X PATCH "https://localhost/v1/families/5a62be07de34500146d9c544" -H "accept: application/json" -H "Authorization: Bearer YOUR_ACCESS_TOKEN" -H "Content-Type: application/json" -d "{\"username\":\"new_family_username\"}"

### Response body

- `200` Updated family data.
    ```json
    {
      "id": "5db202c1bbaa611e0b1d5e53",
      "username": "family01",
      "institution_id": "5a62be07de34500146d9c544",
      "children": [
        {
          "id": "5a62be07de34500146d9c544",
          "username": "BR0001",
          "institution_id": "5a62be07de34500146d9c544",
          "gender": "female",
          "age": 7
        }
      ]
    }
    ```
    
- `400` Validation errors
    - [Invalid JSON format](https://github.com/ocariot/api-gateway/wiki/Validation-errors#invalid-json-format)
        
    - [Invalid family_id](https://github.com/ocariot/api-gateway/wiki/Validation-errors#invalid-id)
        
    - [Invalid institution_id](https://github.com/ocariot/api-gateway/wiki/Validation-errors#invalid-id)
     
    - [Unregistered institution](https://github.com/ocariot/api-gateway/wiki/Validation-errors#unregistered-institution)

    - [Invalid value of children](https://github.com/ocariot/api-gateway/wiki/Validation-errors#invalid-children-attribute-type)

    - [Some ids of children set to null or undefined](https://github.com/ocariot/api-gateway/wiki/Validation-errors#invalid-children-items)
        
    - [Unregistered children](https://github.com/ocariot/api-gateway/wiki/Validation-errors#unregistered-children)
        - Example
            ```json
            {
              "code": 400,
              "message": "It is necessary for children to be registered before proceeding.",
              "description": "The following IDs were verified without registration: 5db05279fcfefe5c3de20497, 5a62be07de34500146d9c544"
            }
            ```
            
    - [When there is at least one empty id in the children attribute](https://github.com/ocariot/api-gateway/wiki/Validation-errors#empty-ids-in-children-attribute)
            
    - [When there is at least one invalid id in the children attribute](https://github.com/ocariot/api-gateway/wiki/Validation-errors#ids-with-invalid-format-in-children)
        - Example
            ```json
            {
              "code": 400,
              "message": "One or more request fields are invalid...",
              "description": "The following IDs from children attribute are not in valid format: 5a62be07de34500146d9c5434, 5db05279fcfefe5c3de204971"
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
        
    - [There is an attempt to update the password](https://github.com/ocariot/api-gateway/wiki/Validation-errors#attempting-to-update-password-on-wrong-route)

- `401` [Unauthorized Error](https://github.com/ocariot/api-gateway/wiki/Unauthorized-Error)

- `403` [Permission Error](https://github.com/ocariot/api-gateway/wiki/Permission-Error)

- `404` [Not Found Error](https://github.com/ocariot/api-gateway/wiki/Not-Found-Error)

- `409` [Conflict Error](https://github.com/ocariot/api-gateway/wiki/Conflict-Error)
    
- `429` [Too Many Requests Error](https://github.com/ocariot/api-gateway/wiki/Too-Many-Requests-Error)

- `500` [Internal Server Error](https://github.com/ocariot/api-gateway/wiki/Internal-Server-Error) 
