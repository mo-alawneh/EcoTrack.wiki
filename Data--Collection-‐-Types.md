## Get All Types

#### Endpoint 
`GET /data-collection/types`

#### Header
`Authorization: Bearer {token}`

#### Response
`STATUS Codes: 200 OK`
```json 
[
    {
        "id": 8,
        "name": "Temperature",
        "unit": "m/s",
        "description": "Test",
        "status": 2,
        "overall_category": 1
    }
]
```

`STATUS Codes: 404 Not Found`
```json 
{
    "message": "There are no types!"
}
```

## Create a Type

#### Endpoint 

`POST /data-collection/types`

#### Header

`Authorization: Bearer {token}`

#### Request

```json
{
    "name" : "Wind speed",
    "unit" : "m/s",
    "description" : "The speed of winds by m/s",
    "overall_category" : 1
}
```
`STATUS Codes: 201 Created`
```json
{
    "message": "Type is updated successfully! "
}
```
`STATUS Codes: 400 Bad Request`
```json
{
    "error": "A similar type was already added!"
}
```
Review Enums section in Wiki.js documentation
>
```json
{
    "error": "Invalid overall category!"
}
```

## Get All Accepted Types

#### Endpoint 
`GET /data-collection/types/accepted`

#### Header
`Authorization: Bearer {token}`

#### Response
`STATUS Codes: 200 OK`
```json 
[
    {
        "id": 8,
        "name": "Temperature",
        "unit": "m/s",
        "description": "Test",
        "status": 2,
        "overall_category": 1
    }
]
```

`STATUS Codes: 404 Not Found`
```json 
{
    "message": "There are no accepted types!"
}
```

## Get All Dirty Types

#### Endpoint 
`GET /data-collection/types/dirty`

#### Header
`Authorization: Bearer {token}`

#### Response
`STATUS Codes: 200 OK`
```json 
[
    {
        "id": 8,
        "name": "Temperature",
        "unit": "m/s",
        "description": "Test",
        "status": 2,
        "overall_category": 1
    }
]
```

`STATUS Codes: 404 Not Found`
```json 
{
    "message": "There are no dirty types!"
}
```

## Get Type By ID

#### Endpoint 
`GET /data-collection/types/{id}`

#### Params
`id: (number, required) The ID of the type`

#### Header
`Authorization: Bearer {token}`

#### Response
`STATUS Codes: 200 OK`
```json 
{
    "id": 9,
    "name": "Wind speed",
    "unit": "m/s",
    "description": "The speed of winds by m/s",
    "status": 1,
    "overall_category": 1
}
```
`STATUS Codes: 404 Not Found`
```json 
{
    "message": "Type not found!"
}
```

## Delete A Type

#### Endpoint 
`DELETE /data-collection/types/{id}`

#### Params
`id: (number, required) The ID of the type`

#### Header
`Authorization: Bearer {token}`

#### Response
`STATUS Codes: 204 No Content`

## Update Type Info

#### Endpoint 
`PATCH /data-collection/types/{id}`

#### Params
`id: (number, required) The ID of the type`

#### Header
`Authorization: Bearer {token}`

#### Body
Can take multiple fields
>
```json
{
    "name" : "Tempreture",
    "unit" : "C"
}
```


#### Response
`STATUS Codes: 200 OK`
```json 
{
    "message": "Type is updated successfully! "
}

```
`STATUS Codes: 400 Bad Request`
```json 
{
    "error": "A similar type was already added!"
}
```
`STATUS Codes: 400 Bad Request`
>
Review Enums section in Wiki.js documentation
>
```json 
{
    "error": "Invalid overall category!"
}
```

## Search About Types

#### Endpoint 
`PATCH /data-collection/types`

#### Header
`Authorization: Bearer {token}`

#### Body
Can take multiple fields
>
```json
{
    "name" : "Tempreture",
    "unit" : "C"
}
```

#### Response
`STATUS Codes: 200 OK`
```json 
[
    {
        "id": 10,
        "name": "Tempreture",
        "unit": "C",
        "description": "The speed of winds by m/s",
        "status": 1,
        "overall_category": 1
    }
]

```
`STATUS Codes: 404 Not Found`
```json 
{
    "message": "Type not found!"
}
```

## Accept A Type

#### Endpoint 
`PATCH /data-collection/types/acceptance/{id}`

#### Params
`id: (number, required) The ID of the type`

#### Header
`Authorization: Bearer {token}`

#### Body
```json
{
    "username" : "mo-alawneh"
}
```

#### Response
`STATUS Codes: 200 OK`
```json 
[
    {
        "id": 10,
        "name": "Tempreture",
        "unit": "C",
        "description": "The speed of winds by m/s",
        "status": 1,
        "overall_category": 1
    }
]

```
`STATUS Codes: 200 OK`
```json 
{
    "message": "Type has been accepted!"
}
```

## Accept A Type

#### Endpoint 
`PATCH /data-collection/types/rejection/{id}`

#### Params
`id: (number, required) The ID of the type`

#### Header
`Authorization: Bearer {token}`

#### Body
```json
{
    "username" : "mo-alawneh"
}
```

#### Response
`STATUS Codes: 200 OK`
```json 
[
    {
        "id": 10,
        "name": "Tempreture",
        "unit": "C",
        "description": "The speed of winds by m/s",
        "status": 1,
        "overall_category": 1
    }
]

```
`STATUS Codes: 200 OK`
```json 
{
    "message": "Type has been rejected!"
}
```





