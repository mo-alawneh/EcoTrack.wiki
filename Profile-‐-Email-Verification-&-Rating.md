# **Email Verification**
## Verify User Email
#### Endpoint 
`GET /profile/verification/{email}`
#### params
`{email}` (string, required): The email of the user.
#### Header
`Authorization: Bearer {token}`
#### Response
`STATUS Codes: 200 OK`
> 
![](https://github.com/mo-alawneh/EcoTrack/blob/main/Screenshots/veri-res.png)


# **Rating**
## Rate A User
#### Endpoint 
`POST /profile/rating`
#### Header
`Authorization: Bearer {token}`
#### Body
![](https://github.com/mo-alawneh/EcoTrack/blob/main/Screenshots/rate-new.png)
#### Response
`STATUS Codes: 200 OK`
> 
![](https://github.com/mo-alawneh/EcoTrack/blob/main/Screenshots/rate-new-res.png)

## Get User Rating
#### Endpoint 
`GET /profile/rating/sepcific/:username`
#### Header
`Authorization: Bearer {token}`
#### Response
`STATUS Codes: 200 OK`
> 
![](https://github.com/mo-alawneh/EcoTrack/blob/main/Screenshots/rate1-res.png)

## Get Top Rated Users
#### Endpoint 
`GET /profile/rating/top`
#### Response
`STATUS Codes: 200 OK`
> 
![](https://github.com/mo-alawneh/EcoTrack/blob/main/Screenshots/rate3-res.png)

## Classify Users Based On Rating
#### Endpoint 
`GET /profile/rating/classes`
#### Response
`STATUS Codes: 200 OK`
> 
![](https://github.com/mo-alawneh/EcoTrack/blob/main/Screenshots/rate2-res.png)
## Classify The Users Based On Their Rating