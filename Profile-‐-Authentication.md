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
