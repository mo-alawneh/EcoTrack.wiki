## Get The Weather Of Your Location

#### Endpoint 
`GET /external/weather/{username}`

#### Params
`username: (string, required) The Identification of the user`

#### Header
`Authorization: Bearer {token}`

#### Response
`STATUS Codes: 200 OK`
```json 
{
    "app_temp": 15.6,
    "aqi": 150,
    "city_name": "Nablus",
    "clouds": 9,
    "country_code": "PS",
    "datetime": "2023-12-28:14",
    "dewpt": 9.5,
    "dhi": 44.42,
    "dni": 408.36,
    "elev_angle": 7.14,
    "ghi": 86.07,
    "gust": 8.3203125,
    "h_angle": 90,
    "lat": 32.2281,
    "lon": 35.237,
    "ob_time": "2023-12-28 14:44",
    "pod": "n",
    "precip": 0,
    "pres": 952.5,
    "rh": 67,
    "slp": 1019.5,
    "snow": 0,
    "solar_rad": 86.1,
    "sources": [
        "analysis",
        "radar",
        "satellite"
    ],
    "state_code": "WE",
    "station": "LLBG",
    "sunrise": "04:39",
    "sunset": "14:44",
    "temp": 15.6,
    "timezone": "Asia/Hebron",
    "ts": 1703774690,
    "uv": 1.1986943,
    "vis": 16,
    "weather": {
        "code": 800,
        "icon": "c01n",
        "description": "Clear sky"
    },
    "wind_cdir": "NE",
    "wind_cdir_full": "northeast",
    "wind_dir": 44,
    "wind_spd": 3.3211913
}
```

## Get The Weather Of Your Location

#### Endpoint 
`GET /external/articles/{topic}`

#### Params
`topic: (string, required) The subject of required articles`

#### Header
`Authorization: Bearer {token}`

#### Response
`STATUS Codes: 200 OK`
```json
[
    {
        "source": {
            "id": "fortune",
            "name": "Fortune"
        },
        "author": "Jeff Grabow",
        "title": "The next Silicon Valley may not exist. Here’s what smaller hubs can do to attract VC dollars",
        "description": "We are seeing some regions begin to reap the benefits of a concerted effort to grow their VC ecosystem, says EY's venture capital leader Jeff Grabow.",
        "url": "https://fortune.com/2022/05/27/next-silicon-valley-exist-smaller-hubs-attract-vc-dollars-startups-entrepreneurs-ey-jeff-grabow/",
        "urlToImage": "https://content.fortune.com/wp-content/uploads/2022/05/GettyImages-569354399.jpg?resize=1200,600",
        "publishedAt": "2022-05-27T13:20:00Z",
        "content": "Skip to Content"
    }
]
```