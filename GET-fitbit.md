### Description

Retrieve app data on Fitbit platform. With this information, customers can use OAuth2 for fitbit authentication and authorization.

Permissions:

* Application, Child, Educator, Family, and HealthProfessional users can retrieve application data on the Fitbit platform. Information used when these users are using OCARIoT DA (Android).

### Scope

> external:sync

### URL

> GET https://localhost/v1/fitbit

### Curl example

> curl -X GET "https://localhost/v1/fitbit" -H "accept: application/json"
    
### Response body

- `200` Successful requisition.
    ```json
    {
      "client_id": "19CT7O",
      "client_secret": "19CT7O"
    }        
    ```

- `401` [Unauthorized Error](https://github.com/ocariot/api-gateway/wiki/Unauthorized-Error)

- `403` [Permission Error](https://github.com/ocariot/api-gateway/wiki/Permission-Error)

- `404` The verify code sended is invalid. There is no data to be returned 
    ```json
    {
        "code": 404,
        "message": "Fitbit client id and secret key not found!"
    }
    ```

- `429` [Too Many Requests Error](https://github.com/ocariot/api-gateway/wiki/Too-Many-Requests-Error)
    
- `500` [Internal Server Error](https://github.com/ocariot/api-gateway/wiki/Internal-Server-Error)
