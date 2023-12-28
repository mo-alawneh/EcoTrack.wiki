# **Authentication**
## **Login**
#### Endpoint 
`POST /profile/auth/login`
#### Body
```json
{
    "username": "najat-mansour",
    "password": "Najat12003$"
}
```
#### Response
`STATUS Codes: 200 OK`
```json
{
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpYXQiOjE3MDM3MjkzNzIsImV4cCI6MTcwMzczNjU3Mn0.oU3fsini19DS_BKpJ_4LZ3xENPiL4rMSrYCdJCQ1C04"
}
```
`STATUS Codes: 401 Unauthorized`
```json
{
    "error": "Invalid username!"
}
```
```json
{
    "error": "Invalid password!"
}
```

## **Logout**
#### Endpoint
`GET /profile/auth/logout`
#### Header
`Authorization: Bearer {token}`
#### Response
`STATUS Codes: 200 OK`
```json
{
    "message": "Logout successfully"
}
```

# **Users**
## Get All Users
#### Endpoint
`GET /profile/users/`
#### Header
`Authorization: Bearer {token}`
#### Response
`STATUS Codes: 200 OK`
```json
[
    {
        "username": "mo-alawneh",
        "first_name": "Mohammad",
        "middle_name": "Abd-Allateef",
        "last_name": "Alawneh",
        "email": "mo.a.alawneh@gmail.com",
        "country": "Palestine",
        "city": "Jenin",
        "permission": 1,
        "category": 1,
        "birth_date": "2002-06-23T21:00:00.000Z",
        "joined_at": "2023-12-22T22:00:00.000Z",
        "score": 0
    },
    {
        "username": "najat-mansour",
        "first_name": "Najaat",
        "middle_name": "Smaeer",
        "last_name": "Mamsour",
        "email": "s12028067@stu.najah.edu",
        "country": "Palestine",
        "city": "Nablus",
        "permission": 1,
        "category": 1,
        "birth_date": "2003-01-26T22:00:00.000Z",
        "joined_at": "2023-12-26T22:00:00.000Z",
        "score": 0
    },
    {
        "username": "test-user",
        "first_name": "Najat",
        "middle_name": "Smaeer",
        "last_name": "Mamsour",
        "email": "s12028099@stu.najah.edu",
        "country": "Palestine",
        "city": "Nablus",
        "permission": 2,
        "category": 2,
        "birth_date": "2003-01-27T22:00:00.000Z",
        "joined_at": "2023-12-27T22:00:00.000Z",
        "score": 0
    },
    {
        "username": "test-user2",
        "first_name": "Najat",
        "middle_name": "Smaeer",
        "last_name": "Mamsour",
        "email": "s12028099@stu.najah.edu",
        "country": "Palestine",
        "city": "Nablus",
        "permission": 2,
        "category": 2,
        "birth_date": "2003-01-27T22:00:00.000Z",
        "joined_at": "2023-12-27T22:00:00.000Z",
        "score": 0
    }
]
```
`STATUS Codes: 404 Not Found`
```json
{
     "message" : "There are no users!"
}
```

## Get User By Username
#### Endpoint
`GET /profile/users/{username}`
#### Params
`{username}` (string, required): The unique identifier of the user.
#### Header
`Authorization: Bearer {token}`
#### Response
`STATUS Codes: 200 OK, 404 Not Found`
```json
{
    "username": "mo-alawneh",
    "first_name": "Mohammad",
    "middle_name": "Abd-Allateef",
    "last_name": "Alawneh",
    "email": "mo.a.alawneh@gmail.com",
    "country": "Palestine",
    "city": "Jenin",
    "permission": 1,
    "category": 1,
    "birth_date": "2002-06-23T21:00:00.000Z",
    "joined_at": "2023-12-22T22:00:00.000Z",
    "score": 0
}
```
`STATUS Codes: 404 Not Found`
```json
{
    "message": "User not found!"
}
```

## Register A New User
#### Endpoint
`POST /profile/users/{username}`
#### params
`{username}` (string, required): The unique identifier of the user.
#### Body
![](https://github.com/mo-alawneh/EcoTrack/blob/main/Screenshots/reg-req.png)
#### Response
`STATUS Codes: 201 Created`
> 
![](https://github.com/mo-alawneh/EcoTrack/blob/main/Screenshots/req-res.png)

## Delete A User
#### Endpoint
`GET /profile/users/{username}`
#### params
`{username}` (string, required): The unique identifier of the user.
#### Header
`Authorization: Bearer {token}`
`STATUS Codes: 204 No Content, 400 Bad Request`
> 
![](https://github.com/mo-alawneh/EcoTrack/blob/main/Screenshots/del-res.png)

## Update User Info 
#### Endpoint
`POST /profile/users/{username}`
#### params
`{username}` (string, required): The unique identifier of the user.
#### Header
`Authorization: Bearer {token}`
#### Body
![](https://github.com/mo-alawneh/EcoTrack/blob/main/Screenshots/update-req1.png)
#### Response
`STATUS Codes: 400 Bad Request`
> 
![](https://github.com/mo-alawneh/EcoTrack/blob/main/Screenshots/update-res1.png)
#### Body
![](https://github.com/mo-alawneh/EcoTrack/blob/main/Screenshots/update-req2.png)
#### Response
`STATUS Codes: 400 Bad Request`
> 
![](https://github.com/mo-alawneh/EcoTrack/blob/main/Screenshots/update-res2.png)
#### Body
![](https://github.com/mo-alawneh/EcoTrack/blob/main/Screenshots/update-req3.png)
#### Response
`STATUS Codes: 400 Bad Request`
> 
![](https://github.com/mo-alawneh/EcoTrack/blob/main/Screenshots/update-res3.png)
#### Body
![](https://github.com/mo-alawneh/EcoTrack/blob/main/Screenshots/update-req4.png)
#### Response
`STATUS Codes: 200 OK`
> 
![](https://github.com/mo-alawneh/EcoTrack/blob/main/Screenshots/update-res4.png)


## Search
#### Endpoint
`POST /profile/users/`
#### Header
`Authorization: Bearer {token}`
#### Body
![](https://github.com/mo-alawneh/EcoTrack/blob/main/Screenshots/s-req1.png)
#### Response
`STATUS Codes: 200 OK`
> 
![](https://github.com/mo-alawneh/EcoTrack/blob/main/Screenshots/s-res.png)
#### Body
![](https://github.com/mo-alawneh/EcoTrack/blob/main/Screenshots/s-req2.png)
#### Response
`STATUS Codes: 200 OK`
> 
![](https://github.com/mo-alawneh/EcoTrack/blob/main/Screenshots/s-res2.png)
#### Body
![](https://github.com/mo-alawneh/EcoTrack/blob/main/Screenshots/s-req3.png)
#### Response
`STATUS Codes: 200 OK`
> 
![](https://github.com/mo-alawneh/EcoTrack/blob/main/Screenshots/s-res.png)
#### Body
![](https://github.com/mo-alawneh/EcoTrack/blob/main/Screenshots/s-req4.png)
#### Response
`STATUS Codes: 404 Not Found`
> 
![](https://github.com/mo-alawneh/EcoTrack/blob/main/Screenshots/s-res4.png)
#### Body
![](https://github.com/mo-alawneh/EcoTrack/blob/main/Screenshots/s-req5.png)
#### Response
`STATUS Codes: 200 OK`
> 
![](https://github.com/mo-alawneh/EcoTrack/blob/main/Screenshots/s-res.png)

## Handle Forget Password
#### Endpoint
`GET /profile/users/new-password`
#### Body
![](https://github.com/mo-alawneh/EcoTrack/blob/main/Screenshots/foreget-req.png)
#### Response
`STATUS Codes: 200 OK`
> 
![](https://github.com/mo-alawneh/EcoTrack/blob/main/Screenshots/forget.png)
