## /v1/farm Get (Get By ID)

### Overfiew
Api for get farm by ID

### API Specification
#### URL
```
GET /v1/farms/{id}
```

#### Request Body
Key| Desc | Type | Requiered |Example Value
-- | -- | -- | -- | ---
id| id of farm | int | true| 10

#### Host
- http://localhost:32001

#### Request Example
```curl
curl --location --request GET 'http://localhost:32001/v1/farms/3'
```

#### List Possibilities Response
#### Success
- Desc : Success
- code : 200
```json
{
    "data": {
        "id": 3,
        "name": "Farm 2",
        "location": "Texas",
        "owner": "John Doe",
        "area": "2 KM",
        "pond_info": [
            ...
            {
                "id": 1,
                "name": "Pond 1",
                "capacity": 100,
                "depth": 10,
                "water_quality": 6,
                "species": "Flying Fish",
                "status": 0
            }
            ...
        ]
    },
    "code": 200,
    "message": "success"
}
```
#### Data Not Found
- Desc : When the farm id is not exists
- Code : 404
```json
{
    "code": 404,
    "message": "Data Not Found"
}
```
#### Bad Request
- Desc : Error when the json request is broken
- Code : 400
```json
{
    "code": 400,
    "message": "Bad Request"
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