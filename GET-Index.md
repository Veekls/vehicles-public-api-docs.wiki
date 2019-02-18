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