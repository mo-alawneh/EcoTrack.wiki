## Get An Intrest By ID

#### Endpoint 
`GET /intrests/specific/{id}`

#### Params
`id: (number, required) The ID of the intrest`

#### Header
`Authorization: Bearer {token}`

#### Response
`STATUS Codes: 200 OK`
```json 
{
    "id": 1,
    "username": "mo-alawneh",
    "type_id": 11,
    "threshold": 30,
    "country": "Palestine",
    "city": "Nablus",
    "town": "Asira"
}
```

`STATUS Codes: 404 Not Found`
```json 
{
    "message": "Intrest not found!"
}
```

## Get All User Resources

#### Endpoint 
`GET /submission/resources/{username}`

#### Params
`username: (string, required) The identification of the user`

#### Header
`Authorization: Bearer {token}`

#### Response
`STATUS Codes: 200 OK`
```json 
[
    {
        "id": 1,
        "username": "mo-alawneh",
        "type_id": 11,
        "threshold": 30,
        "country": "Palestine",
        "city": "Nablus",
        "town": "Asira"
    }
]
```
`STATUS Codes: 404 Not Found`
```json 
{
    "message": "No intrests found!"
}
```

## Add An Intrest

#### Endpoint 

`POST /intrests`

#### Header

`Authorization: Bearer {token}`

#### Body
```json
{
    "username" : "najat-mansour",
    "typeId" : 10,
    "threshold" : 30,
    "location" : {
        "country" : "Palestine",
        "city" : "Nablus",
        "town" : "Asira"
    }
}
```
`STATUS Codes: 201 Created`
```json
{
    "message": "Intrest has been added successfully! "
}
```

## Delete An Intrest

#### Endpoint 
`DELETE /intrests/{id}`

#### Params
`id: (number, required) The ID of the intrest`

#### Header
`Authorization: Bearer {token}`

#### Response
`STATUS Codes: 204 No Content`

## Update An Intrest

#### Endpoint 
`PATCH /intrests/{id}`

#### Params
`id: (number, required) The ID of the issue`

#### Header
`Authorization: Bearer {token}`

#### Body
Can take multiple fields
>
```json
{
    "threshold" : 15,
    "location" : {
        "town" : "Jaba"
    }
}
```

#### Response
`STATUS Codes: 200 OK`
```json 
{
    "message": "Intrest has been updated successfully!"
}
```

## Search About Resources

#### Endpoint 
`PATCH /intrests`

#### Header
`Authorization: Bearer {token}`

#### Body
Can take multiple fields
>
```json
{
    "threshold" : 15,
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
        "id": 1,
        "username": "mo-alawneh",
        "type_id": 11,
        "threshold": 15,
        "country": "Palestine",
        "city": "Nablus",
        "town": "Asira"
    }
]
```

`STATUS Codes: 404 not Found`
```json 
{
    "message": "Intrest not found"
}
```