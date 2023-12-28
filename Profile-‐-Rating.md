# **Rating**
## Rate A User
#### Endpoint 
`POST /profile/rating`
#### Header
`Authorization: Bearer {token}`
#### Body
```json
{
    "ratedUsername" : "mo-alawneh",
    "raterUsername" : "najat-mansour",
    "rating" : 4
}
```
#### Response
`STATUS Codes: 200 OK`
```json
{
    "message": "User is rated successfully!"
}
```
`STATUS Codes: 400 Bad Request`
```json
{
    "error": "Invalid rate"
}
```

## Get User Rating
#### Endpoint 
`GET /profile/rating/sepcific/{username}`
#### Params
`username: (string, required) The Identification of the user`
#### Header
`Authorization: Bearer {token}`
#### Response
`STATUS Codes: 200 OK`
```json
{
    "rate": 4
}
```

## Get Top Rated Users
#### Endpoint 
`GET /profile/rating/top`
#### Response
`STATUS Codes: 200 OK`
```json
[
    {
        "rated_username": "mo-alawneh",
        "average_rating": "4.0000"
    },
    {
        "rated_username": "najat-mansour",
        "average_rating": "4.0000"
    }
]
```

## Classify Users Based On Rating
#### Endpoint 
`GET /profile/rating/classes`
#### Response
`STATUS Codes: 200 OK`
```json
{
    "1": 0,
    "2": 0,
    "3": 0,
    "4": 2,
    "5": 0
}
```