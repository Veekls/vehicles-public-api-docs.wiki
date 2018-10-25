The API works using REST conventions to facilitate resource CRUD.

If you're unfamiliar on how to use a REST API, we recommend you to visit [REST API Tutorial](https://www.restapitutorial.com) for more information.

## Setting up

The API endpoint is https://public.api.veekls.com and it receives and responds JSON data only, so make sure all your requests are `application/json` and always using the `UTF-8` charset.

## API Key

You need an API key to perform basic [HTTP Authorization](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Authorization).

## Quick Example

1. Set request headers:

    `Authorization: Basic dmVla2xzOnlvdXIgYXBpIGtleQ==`

1. Send request:

    `GET https://public.api.veekls.com/vehicles`

1. Response:

    ```
    [
      {
        "_id": "5b4cc7702b244d1b27000000",
        "pictures": {
          "public": [
            "5b4cc7702b244d1b27000000",
            "..."
          ]
        },
        "characteristics": [
          "CHARACTERISTICS.VEHICLE.COMFORT.CD_RECEIVER",
          "CHARACTERISTICS.VEHICLE.COMFORT.ADJUSTABLE_STEERING_WHEEL",
          "CHARACTERISTICS.VEHICLE.COMFORT.POWER_LOCKS",
          "CHARACTERISTICS.VEHICLE.COMFORT.POWER_WINDOW",
          "CHARACTERISTICS.VEHICLE.COMFORT.AM_FM_RECEIVER",
          "CHARACTERISTICS.VEHICLE.EXTERIOR.POWER_MIRRORS",
          "CHARACTERISTICS.VEHICLE.SECURITY.ALARM",
          "CHARACTERISTICS.VEHICLE.SECURITY.REAR_HEADREST"
        ],
        "odometer": 269500,
        "brand": "Mazda",
        "color": "Plateado",
        "model": "323",
        "fuel": "FUEL.UNLEADED",
        "type": "TYPES.VEHICLE.AUTOMOBILE",
        "year": 1993,
        "price": 1680000,
        "promo": {
          "message": "Excelentes condiciones. Un clásico.\n\nSolo ha tenido 3 dueños."
        }
      },
      {
        "_id": "5b4cc7702b244d1b27000001",
        "pictures": {
          "public": [
            "5b4cc7702b244d1b27000001",
            "..."
          ]
        },
        "characteristics": [
          "CHARACTERISTICS.VEHICLE.COMFORT.CD_RECEIVER"
        ],
        "odometer": 254000,
        "brand": "Mazda",
        "color": "Rojo",
        "model": "3",
        "fuel": "FUEL.UNLEADED",
        "type": "TYPES.VEHICLE.AUTOMOBILE",
        "year": 2011,
        "price": 9000000,
        "promo": {
          "message": "Está como nuevo! Único dueño!"
        }
      }
    ]
    ```