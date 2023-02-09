## /v1/ponds Post (Create)

### Overfiew
Api for creating pond info

### API Specification
#### URL
```
POST /v1/ponds
```

#### Request Body
Key| Desc | Type | Requiered |Example Value
-- | -- | -- | -- | ---
name | name of pond(uniq cannot be duplicate) | string | true | Pond 1
capacity | capacity of pond | int | false | 100
depth | depth of pond | int | false | 10
water_quality | water_quality of pond | int | false | 6
species| species that live on pond | string | false | Flying Fish
farm_id| location of pond in which farm | int | true | 1

#### Host
- http://localhost:32001

#### Request Example
```curl
curl --location --request POST 'http://localhost:32001/v1/ponds' \
--header 'Content-Type: application/json' \
--data-raw '{
    "name": "Pond 2",
    "capacity": 100,
    "depth": 10,
    "water_quality": 6,
    "species": "Flying Fish",
    "farm_id": 3
}'
```

#### List Possibilities Response
#### Success
- Desc : Success
- Code : 200
```json
{
    "data": {
        "pond_id": 2
    },
    "code": 200,
    "message": "success"
}
```
#### Duplicate Pond Name
- Desc : Duplicate Pond name
- Code : 200
```json
{
    "code": 200,
    "message": "Pond Is Already Exists"
}
```
#### Farm id is not exists
- Desc : Farm id is not exists
- Code : 200
```json
{
    "code": 200,
    "message": "Farm Is Not Exists"
}
```
#### Farm is reach max number
- Desc : Error when the move pond to max farm
- Code : 200
```json
{
    "code": 200,
    "message": "Farm Already Have Max Ponds"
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
- Desc : Error when farm id or pond name is not valid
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