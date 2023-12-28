## Get User Report
#### Endpoint 
`GET /reports/{username}`

#### Params
`username: (string, required) The identification of the user`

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