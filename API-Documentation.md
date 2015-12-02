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
        }
    ],
    "has_more": false
}
```

## `GET /country/:city_name`

Returns the specified country.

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

