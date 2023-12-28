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
`{username} (string, required): The unique identifier of the user.`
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
`PUT /profile/users/{username}`
#### Params
`{username} (string, required): The identification of the user`
#### Body
```json
{
    "name" : {
        "firstName" : "Najat",
        "middleName" : "Smaeer",
        "lastName" : "Mamsour"
    },
    "email" : "s12028099@stu.najah.edu",
    "password" : "Najat12003$",
    "birthDate" : "2003-01-28",
    "permission" : 2,
    "category" : 2,
    "location" : {
        "country" : "Palestine",
        "city" : "Nablus"
    }
}    
```
#### Response
`STATUS Codes: 201 Created`
```json
{
    "message": "User is registered successfully!"
}
```
`STATUS Codes: 400 Bad Request`
```json
{
    "error": "Username is already used!"
}
```
Password must be with length >= 10 and contains at least one captial letter, one small letter, one digit and one special character. 
>
```json
{
    "error": "Weak Password"
}
```
Review Enums section in Wiki.js documentation
>
```json
{
    "error": "Invalid permission"
}
```
Review Enums section in Wiki.js documentation
>
```json
{
    "error": "Invalid category"
}
```

## Delete A User
#### Endpoint
`DELETE /profile/users/{username}`
#### params
`{username} (string, required): The unique identifier of the user`
#### Header
`Authorization: Bearer {token}`
`STATUS Codes: 204 No Content`
`STATUS Codes: 400 Bad Request`
```json
{
    "error": "Invalid Username!"
}
```

## Update User Info 
#### Endpoint
`POST /profile/users/{username}`
#### params
`{username} (string, required): The unique identifier of the user`
#### Header
`Authorization: Bearer {token}`
#### Body
Can take multiple fields
>
```json
{
    "name" : {
        "firstName" : "Najat",
        "middleName" : "Samer",
        "lastName" : "Mamsour"
    },
    "email" : "s12028067@stu.najah.edu"
} 
```
#### Response
`STATUS Codes: 200 OK`
```json
{
    "message": "User info are updated successfully!"
}
```
`STATUS Codes: 400 Bad Request`
Password must be with length >= 10 and contains at least one captial letter, one small letter, one digit and one special character. 
>
```json
{
    "error": "Weak Password"
}
```
Review Enums section in Wiki.js documentation
>
```json
{
    "error": "Invalid category"
}
```


## Search
#### Endpoint
`POST /profile/users/`
#### Header
`Authorization: Bearer {token}`
#### Body
Can take multiple fields
>
```json
{
    "permission" : 1,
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
        "first_name": "Najat",
        "middle_name": "Samer",
        "last_name": "Mamsour",
        "email": "s12028067@stu.najah.edu",
        "country": "Palestine",
        "city": "Nablus",
        "permission": 1,
        "category": 1,
        "birth_date": "2003-01-26T22:00:00.000Z",
        "joined_at": "2023-12-26T22:00:00.000Z",
        "score": 0
    }
]
```
`STATUS Codes: 404 Not Found`
```json
{
    "message": "User not found!"
}
```

## Handle Forget Password
#### Endpoint
`PATCH /profile/users/new-password`
#### Body
```json
{
    "username" : "mo-alawneh"
}    
```
#### Response
`STATUS Codes: 200 OK`
```json
{
    "message": "Your new password is on the email!"
}
```