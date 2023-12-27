# **Authentication**
## **Login**
#### Endpoint 
`POST /profile/auth/login`
#### Body
![](https://github.com/mo-alawneh/EcoTrack/blob/main/Screenshots/login-req.png)
#### Response
`STATUS Codes: 200 OK`
> 
![](https://github.com/mo-alawneh/EcoTrack/blob/main/Screenshots/login-res.png)
`STATUS Codes: 401 Unauthorized`
>
![](https://github.com/mo-alawneh/EcoTrack/blob/main/Screenshots/auth-res2.png)
`STATUS Codes: 401 Unauthorized`
>
![](https://github.com/mo-alawneh/EcoTrack/blob/main/Screenshots/auth-res.png)

## **Logout**
#### Endpoint
`GET /profile/auth/logout`
#### Header
`Authorization: Bearer {token}`
#### Response
`STATUS Codes: 200 OK`
> 
![](https://github.com/mo-alawneh/EcoTrack/blob/main/Screenshots/logout-res.png)

# **Users**
## Get All Users
#### Endpoint
`GET /profile/users/`
#### Header
`Authorization: Bearer {token}`
#### Response
`STATUS Codes: 200 OK, 404 Not Found`
> 
![](https://github.com/mo-alawneh/EcoTrack/blob/main/Screenshots/getall-req.png)

## Get User By Username
#### Endpoint
`GET /profile/users/{username}`
#### params
`{username}` (string, required): The unique identifier of the user.
#### Header
`Authorization: Bearer {token}`
#### Response
`STATUS Codes: 200 OK, 404 Not Found`
> 
![](https://github.com/mo-alawneh/EcoTrack/blob/main/Screenshots/get1-req.png)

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
#### Sample Email Message 
![](https://github.com/mo-alawneh/EcoTrack/blob/main/Screenshots/forget-email.png)
