## Get Overall Time Statistics

#### Endpoint 
`GET /stats/time`

#### Response
`STATUS Codes: 200 OK`
```json 
{
    "envData": {
        "today": 2,
        "lastWeek": 0,
        "lastMonth": 0,
        "lastYear": 0
    },
    "resourceData": {
        "today": 1,
        "lastWeek": 0,
        "lastMonth": 0,
        "lastYear": 0
    },
    "issueData": {
        "today": 1,
        "lastWeek": 1,
        "lastMonth": 1,
        "lastYear": 1
    }
}
```

## Get User Time Statistics

#### Endpoint 
`GET /stats/time/{username}`

#### Params
`username: (string, required) The Identification of the user`

#### Header
`Authorization: Bearer {token}`

#### Response
`STATUS Codes: 200 OK`
```json
{
    "envData": {
        "today": 1,
        "lastWeek": 0,
        "lastMonth": 0,
        "lastYear": 0
    },
    "resourceData": {
        "today": 1,
        "lastWeek": 0,
        "lastMonth": 0,
        "lastYear": 0
    },
    "issueData": {
        "today": 1,
        "lastWeek": 1,
        "lastMonth": 1,
        "lastYear": 1
    }
}
```

## Get Top Score Users

#### Endpoint 
`GET /stats/score`

#### Response
`STATUS Codes: 200 OK`
```json 
[
    {
        "username": "mo-alawneh",
        "score": 6
    },
    {
        "username": "najat-mansour",
        "score": 4
    }
]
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