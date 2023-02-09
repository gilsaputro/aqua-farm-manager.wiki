## /v1/farm Put (Update)

### Overfiew
Api for Updating or Creating farm info

### API Specification
#### URL
```
PUT /v1/farms
```

#### Request Body
Key| Desc | Type | Requiered |Example Value
-- | -- | -- | -- | ---
name | name of farm (uniq cannot be duplicate) | string | true | Farm 1
location| location of farm | string | false | Depok
owner | owner of farm | string | false | John John
area| area of farm | string | false | 2 KM

*required 1 parameter is filled between location, owner, area

#### Host
- http://localhost:32001

#### Request Example 
```curl
curl --location --request PUT 'http://localhost:32001/v1/farms' \
--header 'Content-Type: application/json' \
--data-raw '{
    "name": "Farm 1",
    "location": "Texas",
    "owner": "John John",
    "area": "3 KM"
}'
```

#### List Possibilities Response
#### Success
- Desc : Success Response
- Code : 200
```json
{
    "data": {
        "id": 1,
        "name": "Farm 1",
        "location": "Texas",
        "owner": "John John",
        "area": "3 KM"
    },
    "code": 200,
    "message": "success"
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
#### Invalid Request
- Desc : Error when farm name is empty or all additional param is not valid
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