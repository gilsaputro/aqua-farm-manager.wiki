## /v1/farm Post (Create)

### Overfiew
Api for creating farm info

### API Specification
#### URL
```
POST /v1/farms
```

#### Request Body
Key| Desc | Type | Requiered |Example Value
-- | -- | -- | -- | ---
name | name of farm (uniq cannot be duplicate) | string | true | Farm 1
location| location of farm | string | false | Depok
owner | owner of farm | string | false | John John
area| area of farm | string | false | 2 KM

#### Host
- http://localhost:32001

#### Request and Response
Request Example : 
```curl
curl --location --request POST 'http://localhost:32001/v1/farms' \
--header 'Content-Type: application/json' \
--data-raw '{
    "name": "Farm 1",
    "location": "Texas",
    "owner": "John Doe",
    "area": "2 KM"
}'
```

Response Example : 


#### List Possibilities Error
#### Success
Desc : Success
code : 200
```json
{
    "data": {
        "id": 1
    },
    "code": 200,
    "message": "success"
}
```
#### Duplicate Farm Name
Desc : Duplicate farm name
Code : 200
```json
{
    "code": 200,
    "message": "Farm Already Exists"
}
```
#### Bad Request
Desc : Error when the json request is broken
Code : 400
```json
{
    "code": 400,
    "message": "Bad Request"
}
```
#### Invalid Request
Desc : Error when farm name is empty
Code : 400
```json
{
    "code": 400,
    "message": "Invalid Parameter Request"
}
```
#### Internal Server Error
Desc : Error internal server process
Code : 500
```json
{
    "code": 500,
    "message": "Internal Server Error"
}
```