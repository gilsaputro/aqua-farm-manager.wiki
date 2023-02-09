## /v1/ponds Put (Update)

### Overfiew
Api for Updating or Creating farm info

### API Specification
#### URL
```
PUT /v1/ponds
```

#### Request Body
Key | Desc | Type | Requiered | Example Value
-- | -- | -- | -- | --
name | name of pond | string | true | Pond 1
capacity | capacity of pond | int | false | 100
depth | depth of pond | int | false | 10
water_quality | water_quality of pond | int | false | 6
species | species that live on pond | string | false | Flying Fish
farm_id | location of pond in which farm | int | false | 1

*required 1 parameter is filled between capacity, depth, water_quality, farm_id

#### Host
- http://localhost:32001

#### Request Example 
```curl
curl --location --request PUT 'http://localhost:32001/v1/ponds' \
--header 'Content-Type: application/json' \
--data-raw '{
    "name": "Pond 3",
    "farm_id": 4,
    "capacity": 100,
    "depth": 10,
    "water_quality": 6,
    "species": "ikan mas 2"
}'
```

#### List Possibilities Response
#### Success
- Desc : Success Response
- Code : 200
```json
{
    "data": {
        "id": 4,
        "name": "Pond 3",
        "capacity": 100,
        "depth": 100,
        "water_quality": 100,
        "species": "ikan mas 2",
        "farm_id": 4
    },
    "code": 200,
    "message": "success"
}
```
#### Farm not exists
- Desc : Error when the farm id is not exists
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
- Desc : Error when pond name is empty or all additional param is not valid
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