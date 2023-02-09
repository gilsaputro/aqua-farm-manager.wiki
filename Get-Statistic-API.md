## /v1/stat Get

### Overfiew
Api for get statistic for all api

### API Specification
#### URL
```
GET /v1/stat
```

#### Host
- http://localhost:32001

#### Request Example
```curl
curl --location --request GET 'http://localhost:32001/v1/stat'
```

#### List Possibilities Response
#### Success
- Desc : Success
- Code : 200
```json
{
    "data": {
        "DELETE /v1/farms": {
            "count": 7,
            "unique_user_agent": 1,
            "num_success": 5,
            "num_error": 2
        },
        "GET /v1/farms": {
            "count": 11,
            "unique_user_agent": 1,
            "num_success": 4,
            "num_error": 7
        },
        "GET /v1/ponds": {
            "count": 1,
            "unique_user_agent": 1,
            "num_success": 0,
            "num_error": 1
        },
        "POST /v1/farms": {
            "count": 9,
            "unique_user_agent": 1,
            "num_success": 4,
            "num_error": 5
        },
        "POST /v1/ponds": {
            "count": 2,
            "unique_user_agent": 1,
            "num_success": 2,
            "num_error": 0
        },
        "PUT /v1/farms": {
            "count": 5,
            "unique_user_agent": 1,
            "num_success": 1,
            "num_error": 4
        }
    },
    "code": 200,
    "message": "success"
}
```
#### Internal Server Error
- Desc : Error internal server process
- Code : 500
```json
{
    "code": 500,
    "message": "Internal Server Error"
}
```