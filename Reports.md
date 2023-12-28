## Get User Report
#### Endpoint 
`GET /reports/{username}`

#### Params
`id: (number, required) The ID of the type`

#### Header
`Authorization: Bearer {token}`

#### Response
`STATUS Codes: 200 OK`
```json
{
    "message": "User Report Generated",
    "path": "out/mo-alawneh.pdf"
}
```