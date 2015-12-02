Welcome to the api-calidad-aire wiki!

## `GET /countries`

Returns all the countries.

Response body example:

```json
{
    "data": [
        {
            "id": "564eacf73372c318b2aee2df",
            "id_country": null,
            "latitude": null,
            "level": "country",
            "longitude": null,
            "name": "M\u00e9xico",
            "timezone": "GMT +6"
        },
        {
            "id": "564eacf73372c318b2aee2df",
            "id_country": null,
            "latitude": null,
            "level": "country",
            "longitude": null,
            "name": "M\u00e9xico",
            "timezone": "GMT +6"
        }
    ],
    "has_more": false
}
```

## `GET /countries/:country_name`

Returns the specified country.

Response body example:

```json
{
    "data": [
        {
            "id": "564eacf73372c318b2aee2df",
            "id_country": null,
            "latitude": null,
            "level": "country",
            "longitude": null,
            "name": "M\u00e9xico",
            "timezone": "GMT +6"
        }
    ],
    "has_more": false
}
```

## `GET /cities`

Returns all the cities.

Response body example:

```json
{
    "data": [
        {
            "id": "564ead563372c318b2aee2e0",
            "id_city": null,
            "id_country": "MX",
            "latitude": null,
            "level": "city",
            "longitude": null,
            "name": "Ciudad de M\u00e9xico",
            "timezone": "GMT +6"
        },
        {
            "id": "564ead703372c318b2aee2e1",
            "id_city": null,
            "id_country": "MX",
            "latitude": null,
            "level": "city",
            "longitude": null,
            "name": "Monterrey",
            "timezone": "GMT +6"
        }
    ],
    "has_more": false
}
```

## `GET /countries/:city_name`

Returns the specified city.

Response body example:

```json
{
    "data": [
        {
            "id": "564ead703372c318b2aee2e1",
            "id_city": null,
            "id_country": "MX",
            "latitude": null,
            "level": "city",
            "longitude": null,
            "name": "Monterrey",
            "timezone": "GMT +6"
        }
    ],
    "has_more": false
}
```



## `GET /stations`

Returns all the stations.

Response body example:

```json
{
    "data": [
        {
            "id": "564eae1f3372c3924116b886",
            "id_city": "CDMX",
            "id_country": "MX",
            "id_station": null,
            "latitude": null,
            "level": "station",
            "longitude": null,
            "name": "Tacubaya",
            "timezone": "GMT +6"
        },
        {
            "id": "564eae383372c3924116b887",
            "id_city": "MTY",
            "id_country": "MX",
            "id_station": null,
            "latitude": null,
            "level": "station",
            "longitude": null,
            "name": "Cerro de la Campana",
            "timezone": "GMT +6"
        }
    ],
    "has_more": false
}
```

## `GET /countries/:station_name`

Returns the specified station.

Response body example:

```json
{
    "data": [
        {
            "id": "564eae383372c3924116b887",
            "id_city": "MTY",
            "id_country": "MX",
            "id_station": null,
            "latitude": null,
            "level": "station",
            "longitude": null,
            "name": "Cerro de la Campana",
            "timezone": "GMT +6"
        }
    ],
    "has_more": false
}
```

## `GET /methods`

Returns all the methods.

Response body example:

```json
{
    "data": [
        {
            "id": "564ea8313372c318b2aee2dd",
            "method_device": "Supermaquin\u00f3n 1",
            "method_id": "met1",
            "method_protocol": "Pasito 1, Pasito 2, Pasito tun tun",
            "method_shortdescription": null
        },
        {
            "id": "564ea8313372c318b2aee2dd",
            "method_device": "Supermaquin\u00f3n 2",
            "method_id": "met1",
            "method_protocol": "Pasito 1, Pasito 2, Pasito tun tun",
            "method_shortdescription": null
        },
    ],
    "has_more": false
}
```

## `GET /countries/:method_id`

Returns the specified method.

Response body example:

```json
{
    "data": [
        {
            "id": "564eae383372c3924116b887",
            "id_city": "MTY",
            "id_country": "MX",
            "id_station": null,
            "latitude": null,
            "level": "station",
            "longitude": null,
            "name": "Cerro de la Campana",
            "timezone": "GMT +6"
        }
    ],
    "has_more": false
}
```



