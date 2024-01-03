## Add A New Env-Data
#### Endpoint
`POST /data-collection/env-data`
#### Header
`Authorization: Bearer {token}`
#### Body
```json
{
    "username" : "mo-alawneh",
    "data" : {
        "type" : 10,
        "value" : 3,
        "source" : 1,
        "description" : "A sample of wind speed in winter!"
    },
    "collectedDateTime" : "2022-04-15 : 22:01:22",
    "location" : {
        "country" : "Palestine",
        "city" : "Jenin",
        "town" : "Jaba'"
    }
}
```
#### Response
`STATUS Codes: 201 Created`
```json
{
    "message": "The recored has been added successfully! "
}
```
`STATUS Codes: 400 Bad Request`
>
Review Enums section in Wiki.js documentation
>
```json
{
    "error": "Invalid source!"
}
```
`STATUS Codes: 400 Bad Request`
```json
{
    "error": "You cannot add to a dirty type!"
}
```

## Add A Env-Data using Excel Sheet
#### Endpoint
`POST /data-collection/env-data/excel-sheet`
#### Header
`Authorization: Bearer {token}`
#### Body
```json
{
    "username" : "mo-alawneh",
    "path" : "resources\\data.xlsx"
}
```
#### Response
`STATUS Codes: 201 Created`
```json
{
    "message": "The recored has been added successfully! "
}
```
`STATUS Codes: 400 Bad Request`
>
Review Enums section in Wiki.js documentation
>
```json
{
    "error": "Invalid source!"
}
```
`STATUS Codes: 400 Bad Request`
```json
{
    "error": "You cannot add to a dirty type!"
}


```

## Get All Env-Data
#### Endpoint
`GET /data-collection/env-data`
#### Response
`STATUS Codes: 200 OK`
```json
[
    {
        "id": "a3847f4b-2b9d-424e-9bd0-56bd7ec4e62e",
        "username": "mo-alawneh",
        "type": 10,
        "value": 14,
        "source": 1,
        "description": "Winter is comming!",
        "collected_date_time": "2022-04-14T21:00:00.000Z",
        "added_date": "2023-12-27T22:00:00.000Z",
        "country": "Palestine",
        "city": "Nablus",
        "town": "Asira"
    },
    {
        "id": "f393b688-72ed-447e-a761-9e59aeff87a4",
        "username": "mo-alawneh",
        "type": 11,
        "value": 4,
        "source": 1,
        "description": "Test description",
        "collected_date_time": "2022-12-12T10:12:23.000Z",
        "added_date": "2023-12-27T22:00:00.000Z",
        "country": "Palestine",
        "city": "Jenin",
        "town": "Jaba"
    }
]
```
`STATUS Codes: 404 Not Found`
```json
{
    "message": "No records found!"
}
```

## Get All User Env-Data
#### Endpoint
`GET /data-collection/env-data/{username}`
#### Params
`username: (string, required) The Identification of the user`
#### Header
`Authorization: Bearer {token}`
#### Response
`STATUS Codes: 200 OK`
```json
[
    {
        "id": "a3847f4b-2b9d-424e-9bd0-56bd7ec4e62e",
        "username": "mo-alawneh",
        "type": 10,
        "value": 14,
        "source": 1,
        "description": "Winter is comming!",
        "collected_date_time": "2022-04-14T21:00:00.000Z",
        "added_date": "2023-12-27T22:00:00.000Z",
        "country": "Palestine",
        "city": "Nablus",
        "town": "Asira"
    }
]
```
`STATUS Codes: 404 Not Found`
```json
{
    "message": "User has no records!"
}
```

## Get Env-Data By ID
#### Endpoint
`GET /data-collection/env-data/specific/{id}`
#### Params
`id: (number, required) The Identification of the Env-Data`
#### Header
`Authorization: Bearer {token}`
#### Response
`STATUS Codes: 200 OK`
```json
{
    "id": "a3847f4b-2b9d-424e-9bd0-56bd7ec4e62e",
    "username": "mo-alawneh",
    "type": 10,
    "value": 14,
    "source": 1,
    "description": "Winter is comming!",
    "collected_date_time": "2022-04-14T21:00:00.000Z",
    "added_date": "2023-12-27T22:00:00.000Z",
    "country": "Palestine",
    "city": "Nablus",
    "town": "Asira"
}
```
`STATUS Codes: 404 Not Found`
```json
{
    "message": "EnvData not found!"
}
```

## Delete An Env-Data
#### Endpoint
`DELETE /data-collection/env-data/{id}`
#### Params
`id: (number, required) The Identification of the Env-Data`
#### Header
`Authorization: Bearer {token}`
#### Response
`STATUS Codes: 204 No Content`
```json
{
    "message": "The recored has been added successfully! "
}
```

## Update An Env-Data
#### Endpoint
`PATCH /data-collection/env-data/{id}`
#### Params
`id: (number, required) The Identification of the Env-Data`
#### Header
`Authorization: Bearer {token}`
#### Body
Can take multiple fields
>
```json
{
    "data" : {
        "value" : 15
    },
    "location" : {
        "country" : "Jordan"
    }
}
```
#### Response
`STATUS Codes: 200 OK`
```json
{
    "message": "The recored has been added successfully! "
}
```
`STATUS Codes: 400 Bad Request`
>
Review Enums section in Wiki.js documentation
>
```json
{
    "error": "Invalid source!"
}
```
`STATUS Codes: 400 Bad Request`
```json
{
    "error": "You cannot add to a dirty type!"
}
```

## Search About Env-Data
#### Endpoint
`PATCH /data-collection/env-data`
#### Header
`Authorization: Bearer {token}`
#### Body
Can take multiple fields
>
```json
{
    "data" : {
        "source" : "1"
    }, 
    "location" : {
        "country" : "Palestine"
    }
}
```
#### Response
`STATUS Codes: 200 OK`
```json
[
{
        "id": "a3847f4b-2b9d-424e-9bd0-56bd7ec4e62e",
        "username": "mo-alawneh",
        "type": 10,
        "value": 14,
        "source": 1,
        "description": "Winter is comming!",
        "collected_date_time": "2022-04-14T21:00:00.000Z",
        "added_date": "2023-12-27T22:00:00.000Z",
        "country": "Palestine",
        "city": "Nablus",
        "town": "Asira"
    }
]
```
`STATUS Codes: 404 Not Found`
```json
{
    "message": "EnvData not found!"
}
```


