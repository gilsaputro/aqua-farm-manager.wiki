## /v1/ponds/{id} Get (Get By ID)

### Overfiew
Api for get ponds by ID

### API Specification
#### URL
```
GET /v1/ponds/{id}
```

#### Request Body
Key| Desc | Type | Requiered |Example Value
-- | -- | -- | -- | ---
id| id of ponds | int | true| 10

#### Host
- http://localhost:32001

#### Request Example
```curl
curl --location --request GET 'http://localhost:32001/v1/ponds/4'
```

#### List Possibilities Response
#### Success
- Desc : Success
- code : 200
```json
{
    "data": {
        "id": 4,
        "name": "Pond 3",
        "capacity": 0,
        "depth": 0,
        "water_quality": 0,
        "species": "",
        "farm": {
            "id": 4,
            "name": "Farm 2",
            "location": "Texas",
            "owner": "John Doe",
            "area": "2 KM"
        }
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
- Desc : Error when the request is not int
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