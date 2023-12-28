# **Email Verification**
## Verify User Email
#### Endpoint 
`GET /profile/verification/{email}`
#### Params
`{email} (string, required): The email of the user`
#### Header
`Authorization: Bearer {token}`
#### Response
`STATUS Codes: 200 OK`
```json
{
    "verificationCode": 1843
}
```