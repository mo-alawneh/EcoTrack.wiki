## Get All Issues

#### Endpoint 
`GET /submission/issues`

#### Header
`Authorization: Bearer {token}`

#### Response
`STATUS Codes: 200 OK`
```json 
[
    {
        "id": 2,
        "name": "Pollution",
        "description": "7th Octobar war caused a serios major pollution problem in Gaza!",
        "country": "Palestine",
        "city": "Gaza",
        "town": "Rafah",
        "assessment": 1,
        "username": "mo-alawneh",
        "date": "2023-12-26T22:00:00.000Z"
    }
]
```

`STATUS Codes: 404 Not Found`
```json 
{
    "message": "No issues found!"
}
```

## Get An Issue By ID

#### Endpoint 
`GET /submission/issues/specific/{id}`

#### Params
`id: (number, required) The ID of the issue`

#### Header
`Authorization: Bearer {token}`

#### Response
`STATUS Codes: 200 OK`
```json 
{
    "id": 2,
    "name": "Pollution",
    "description": "7th Octobar war caused a serios major pollution problem in Gaza!",
    "country": "Palestine",
    "city": "Gaza",
    "town": "Rafah",
    "assessment": 1,
    "username": "mo-alawneh",
    "date": "2023-12-26T22:00:00.000Z"
}
```

`STATUS Codes: 404 Not Found`
```json 
{
    "message": "No issues found!"
}
```

## Get All User Issues

#### Endpoint 
`GET /submission/issues/{username}`

#### Params
`username: (string, required) The identification of the user`

#### Header
`Authorization: Bearer {token}`

#### Response
`STATUS Codes: 200 OK`
```json 
[
    {
        "id": 2,
        "name": "Pollution",
        "description": "7th Octobar war caused a serios major pollution problem in Gaza!",
        "country": "Palestine",
        "city": "Gaza",
        "town": "Rafah",
        "assessment": 1,
        "username": "mo-alawneh",
        "date": "2023-12-26T22:00:00.000Z"
    },
    {
        "id": 4,
        "name": "Deforestation",
        "description": "A minor pollution problem is occured in Nablus",
        "country": "Jordan",
        "city": "Nablus",
        "town": "Asira",
        "assessment": 2,
        "username": "mo-alawneh",
        "date": "2023-12-27T22:00:00.000Z"
    }
]
```
`STATUS Codes: 404 Not Found`
```json 
{
    "message": "No issues found!"
}
```

## Get Recentlly Added Issues

#### Endpoint 
`GET /submission/issues/time/recent`

#### Header
`Authorization: Bearer {token}`

#### Response
`STATUS Codes: 200 OK`
```json 
[
    {
        "id": 4,
        "name": "Pollution",
        "description": "A minor pollution problem is occured in Nablus",
        "country": "Palestine",
        "city": "Nablus",
        "town": "Asira",
        "assessment": 2,
        "username": "mo-alawneh",
        "date": "2023-12-27T22:00:00.000Z"
    },
    {
        "id": 2,
        "name": "Pollution",
        "description": "7th Octobar war caused a serios major pollution problem in Gaza!",
        "country": "Palestine",
        "city": "Gaza",
        "town": "Rafah",
        "assessment": 1,
        "username": "mo-alawneh",
        "date": "2023-12-26T22:00:00.000Z"
    }
]
```

`STATUS Codes: 404 Not Found`
```json 
{
    "message": "No issues found!"
}
```

## Add An Issue

#### Endpoint 

`POST /submission/issues`

#### Header

`Authorization: Bearer {token}`

#### Body
```json
{
    "name" : "Pollution",
    "description" : "A minor pollution problem is occured in Nablus",
    "location" : {
        "country" : "Palestine",
        "city" : "Nablus",
        "town" : "Asira"
    },
    "assessment" : 2,
    "username" : "mo-alawneh",
    "date" : "2023-07-12"
}
```
`STATUS Codes: 201 Created`
```json
{
    "message": "Issue has been created successfully!"
}
```
`STATUS Codes: 400 Bad Request`
>
Review Enums section in Wiki.js documentation
>
```json
{
    "message": "Invalid assessment"
}
```

## Delete An Issue

#### Endpoint 
`DELETE /submission/issues/{id}`

#### Params
`id: (number, required) The ID of the issue`

#### Header
`Authorization: Bearer {token}`

#### Response
`STATUS Codes: 204 No Content`

## Update An Issue

#### Endpoint 
`PATCH /submission/issues/{id}`

#### Params
`id: (number, required) The ID of the issue`

#### Header
`Authorization: Bearer {token}`

#### Body
Can take multiple fields
>
```json
{
    "name" : "Deforestation",
    "location" : {
        "country" : "Jordan"
    },
    "assessment" : 2
}
```
#### Response
`STATUS Codes: 200 OK`
```json 
{
    "message": "Issue has been updated successfully! "
}
```

`STATUS Codes: 400 Bad Request`
>
Review Enums section in Wiki.js documentation
>
```json 
{
    "message": "Invalid assessment"
}
```

## Search About Issues

#### Endpoint 
`PATCH /submission/issues/{id}`

#### Params
`id: (number, required) The ID of the issue`

#### Header
`Authorization: Bearer {token}`

#### Body
```json
Can take multiple fields
>
{
    "location" : {
        "country" : "Palestine"
    },
    "assessment" : 2
}
```
#### Response
`STATUS Codes: 200 OK`
```json 
[
    {
        "id": 2,
        "name": "Pollution",
        "description": "7th Octobar war caused a serios major pollution problem in Gaza!",
        "country": "Palestine",
        "city": "Gaza",
        "town": "Rafah",
        "assessment": 1,
        "username": "mo-alawneh",
        "date": "2023-12-26T22:00:00.000Z"
    }
]
```

`STATUS Codes: 404 not Found`
```json 
{
    "message": "Issue not found"
}
```





