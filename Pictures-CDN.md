## HTTP Endpoint

Veekls pictures CDN.

#### Methods:
- `GET`

#### URL:
- `https://pictures.veekls.com/:_id/`
- `https://pictures.veekls.com/:_id/:filename/`

#### Path Params:
- `_id`: Required - The picture's unique identifier.
  - A 24 char HEX string.

- `filename`: Optional - A custom file name to download the picture as.
  - A custom string including extension. Only `.jpg` is supported.