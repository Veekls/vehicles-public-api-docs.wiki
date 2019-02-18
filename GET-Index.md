## HTTP Endopint

Please refer to the [Getting Started](https://github.com/Veekls/vehicles-public-api-docs/wiki/Getting-Started) page to learn how to set the authorization headers.

### Request
#### Method:
- `GET`

#### URL:
- `https://vehicles.public.api.veekls.com/`

#### Headers:
- `Authorization`: Required - The authorization credentials.
  - Base64 string.

#### Path Parameters:
- None.

#### Query String Parameters:
- `skip`: Optional -The number of records to skip for pagination.
  - Numeric value from `0` to `n`.

- `limit`: Optional - The maximum number of records to return.
  - Numeric value from `1` to `50`.

### Response
#### Headers:
- `Total-Count`: The total records found.
  - Numeric value from `0` to `n`.

#### Status Codes:
- `200`: The request was successful and contains data.
- `204`: The request was successful but there's no data available.
- `400`: The request was unsuccessful because no active Organization was matched.
- `401`: The request was unsuccessful because no authorization credentials were provided.
- `403`: The request was unsuccessful because provided authorization credentials were invalid.
- `500`: The request was unsuccessful because an unknown error occurred.

#### Body:
- `JSON`: A JSON array with the following structure:

```js
[
  {
    // 1
    "_id": String, // String 24 char HEX value.
    "odometer": Number, // Numeric value from `0` to `n`.
    "price": Number, // Numeric value from `0` to `n`.
    "gearbox": String, // Const String value.
    "brand": String,
    "model": String,
    "color": String,
    "fuel": String, // Const string value.
    "type": String, // Const string value.
    "year": Number, // Numeric value from `1809` to `n`.
    "plate": String,
    "version": String, // Optional.
    "characteristics": [String], // Const string value array (might be empty).
    "pictures": [String], // String 24 char HEX value array (might be empty).
    "reservedAt": String, // Date ISO string value (optional).
    "promo": {
      "message": String // Optional.
    }
  },
  {
    // 2
    // ...
  },
  {
    // n
    // ...
  }
]
```