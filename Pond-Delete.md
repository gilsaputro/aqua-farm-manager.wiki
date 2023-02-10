## /v1/ponds Delete (Delete)

### Overfiew
Api for delete pond info

### API Specification
#### URL
```
Delete /v1/ponds
```

#### Request Body
Key| Desc | Type | Requiered |Example Value
-- | -- | -- | -- | ---
id| id of farm | string | true | Farm 1
name | name of farm | string | true | Farm 1

*it only can be used using id or name

#### Host
- http://localhost:32001

#### Request Example
```curl
curl --location --request DELETE 'http://localhost:32001/v1/ponds' \
--header 'Content-Type: application/json' \
--data-raw '{
    "name" : "Ponds 2"
}
'
```
```curl
curl --location --request DELETE 'http://localhost:32001/v1/ponds' \
--header 'Content-Type: application/json' \
--data-raw '{
    "id" : 1
}
'
```

#### List Possibilities Response
#### Success
- Desc : Success
- Code : 200
```json
{
    "data": {
        "id": 3,
        "name": "Pond 2"
    },
    "code": 200,
    "message": "success"
}
```
#### Pond is Not Exists
- Desc : Error when pond is not exists
- Code : 404
```json
{
    "code": 404,
    "message": "Pond Is Not Exists"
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
- Desc : Error when pond name and pond id is not valid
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