## /v1/farm Get (List All)

### Overfiew
Api for get list all farm using paginating

### API Specification
#### URL
```
GET /v1/farms
```

#### Request Body
Key| Desc | Type | Requiered |Example Value
-- | -- | -- | -- | ---
size| size of page if the value < 0 or > 20 it will be set as 20 | int | false | 10
cursor| location of page if the value < 1 it will be set as 1 | int | false | 1

#### Host
- http://localhost:32001

#### Request Example
```curl
curl --location --request GET 'http://localhost:32001/v1/farms' \
--header 'Content-Type: application/json' \
--data-raw '{
    "size" : 20,
    "cursor" : 1
}'
```

#### List Possibilities Response
#### Success
- Desc : Success
- Code : 200
```json
{
    "data": {
        "farms": [
            ...
            {
                "id": 2,
                "name": "Farm 2",
                "location": "",
                "owner": "",
                "area": "",
                "list_pondID": null
            }
            ...
        ]
    },
    "code": 200,
    "message": "success"
}
```
#### Data Not Found
- Desc : When the page/cursor is not have list farm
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