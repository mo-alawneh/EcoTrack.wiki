## Get All Resources

#### Endpoint 
`GET /submission/resources`

#### Header
`Authorization: Bearer {token}`

#### Response
`STATUS Codes: 200 OK`
```json 
[
    {
        "id": 2,
        "username": "mo-alawneh",
        "title": "AI in eco-systems",
        "description": "A trending article in eco-system enchancment",
        "link": "https://www.test.com/ai-eco-sys",
        "date": "2023-12-27T22:00:00.000Z"
    }
]
```

`STATUS Codes: 404 Not Found`
```json 
{
    "message": "No resources found!"
}
```

## Get A Resource By ID

#### Endpoint 
`GET /submission/resources/specific/{id}`

#### Params
`id: (number, required) The ID of the resource`

#### Header
`Authorization: Bearer {token}`

#### Response
`STATUS Codes: 200 OK`
```json 
{
    "id": 2,
    "username": "mo-alawneh",
    "title": "AI in eco-systems",
    "description": "A trending article in eco-system enchancment",
    "link": "https://www.test.com/ai-eco-sys",
    "date": "2023-12-27T22:00:00.000Z"
}
```

`STATUS Codes: 404 Not Found`
```json 
{
    "message": "No resource found"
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
        "id": 2,
        "username": "mo-alawneh",
        "title": "AI in eco-systems",
        "description": "A trending article in eco-system enchancment",
        "link": "https://www.test.com/ai-eco-sys",
        "date": "2023-12-27T22:00:00.000Z"
    }
]
```
`STATUS Codes: 404 Not Found`
```json 
{
    "message": "No resources found!"
}
```

## Get Recentlly Added Resources

#### Endpoint 
`GET /submission/resources/time/recent`

#### Header
`Authorization: Bearer {token}`

#### Response
`STATUS Codes: 200 OK`
```json 
[
    {
        "id": 2,
        "username": "mo-alawneh",
        "title": "AI in eco-systems",
        "description": "A trending article in eco-system enchancment",
        "link": "https://www.test.com/ai-eco-sys",
        "date": "2023-12-27T22:00:00.000Z"
    }
]
```

`STATUS Codes: 404 Not Found`
```json 
{
    "message": "No resources found!"
}
```

## Add A Resource

#### Endpoint 

`POST /submission/resources`

#### Header

`Authorization: Bearer {token}`

#### Body
```json
{
    "username" : "mo-alawneh",
    "title" : "AI in eco-systems",
    "description" : "A trending article in eco-system enchancment",
    "link" : "https://www.test.com/ai-eco-sys"
}
```
`STATUS Codes: 201 Created`
```json
{
    "message": "Resource has been created successfully!"
}
```

## Delete A Resource

#### Endpoint 
`DELETE /submission/resources/{id}`

#### Params
`id: (number, required) The ID of the resource`

#### Header
`Authorization: Bearer {token}`

#### Response
`STATUS Codes: 204 No Content`

## Update A Resource

#### Endpoint 
`PATCH /submission/resources/{id}`

#### Params
`id: (number, required) The ID of the issue`

#### Header
`Authorization: Bearer {token}`

#### Body
Can take multiple fields
>
```json
{
    "title" : "A.I. in Eco-Systems",
    "description" : "A trending article in usage of A.I. eco-system enchancment"
}
```

#### Response
`STATUS Codes: 200 OK`
```json 
{
    "message": "Resource updated successfully!"
}
```

## Search About Resources

#### Endpoint 
`PATCH /submission/resources`

#### Header
`Authorization: Bearer {token}`

#### Body
Can take multiple fields
>
```json
{
    "title" : "A.I. in Eco-Systems",
    "username" : "mo-alawneh"
}
```

#### Response
`STATUS Codes: 200 OK`
```json 
[
    {
        "id": 2,
        "username": "mo-alawneh",
        "title": "A.I. in Eco-Systems",
        "description": "A trending article in usage of A.I. eco-system enchancment",
        "link": "https://www.test.com/ai-eco-sys",
        "date": "2023-12-27T22:00:00.000Z"
    }
]
```

`STATUS Codes: 404 not Found`
```json 
{
    "message": "Resource not found"
}
```