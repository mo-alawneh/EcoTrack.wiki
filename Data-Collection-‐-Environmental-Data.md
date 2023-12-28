# Environmental Data

## Add A New Env-Data
#### Endpoint
`POST /data-collection/env-data/{username}`
#### Params
`{username} (string, required): The unique identifier of the user`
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
```json
{
    "error": "Weak Password"
}
```