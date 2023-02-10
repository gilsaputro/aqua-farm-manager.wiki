## /v1/farm Delete (Delete)

### Overfiew
Api for delete farm info, if the farm is still have ponds the request will be decline

### API Specification
#### URL
```
Delete /v1/farms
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
curl --location --request DELETE 'http://localhost:32001/v1/farms' \
--header 'Content-Type: application/json' \
--data-raw '{
    "name": "Farm 1"
}
'
```

```curl
curl --location --request DELETE 'http://localhost:32001/v1/farms' \
--header 'Content-Type: application/json' \
--data-raw '{
    "id": 1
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
        "id": 1,
        "name": "Farm 1"
    },
    "code": 200,
    "message": "success"
}
```
#### Farm is Not Exists
- Desc : Error when farm is not exists
- Code : 404
```json
{
    "code": 404,
    "message": "Farm Is Not Exists"
}
```
#### Cannot delete farm wit exists ponds
- Desc : Error when farm still have ponds
- Code : 409
```json
{
    "code": 409,
    "message": "Cannot Delete Farm While Ponds Is Exists"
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
- Desc : Error when farm name and farm id is not valid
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