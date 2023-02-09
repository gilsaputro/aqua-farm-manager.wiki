## /v1/farm/{id} DELETE (Delete With Dependencies)

### Overfiew
Api for Delete farms with all dependencies ponds

### API Specification
#### URL
```
DELETE /v1/farms/{id}
```

#### Request Body
Key| Desc | Type | Requiered |Example Value
-- | -- | -- | -- | ---
id| id of farm | int | true| 10

#### Host
- http://localhost:32001

#### Request Example
```curl
curl --location --request DELETE 'http://localhost:32001/v1/farms/3'
```

#### List Possibilities Response
#### Success
- Desc : Success
- Code : 200
```json
{
    "data": {
        "id": 3,
        "name": "Farm 2",
        "ponds_id": [
            1,
            2
        ]
    },
    "code": 200,
    "message": "success"
}
```
#### Farm Is Not Exists
- Desc : When the farm id is not exists
- Code : 200
```json
{
    "code": 200,
    "message": "Farm Is Not Exists"
}
```
#### Invalid Parameter Request
- Desc : Error when the request not int
- Code : 400
```json
{
    "code": 400,
    "message": "Invalid Parameter Request"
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