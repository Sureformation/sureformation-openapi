# Sure Formation OpenAPI spec

[![CI](https://github.com/Sureformation/sureformation-openapi/actions/workflows/validate.yml/badge.svg)](https://github.com/Sureformation/sureformation-openapi/actions/workflows/validate.yml) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

`openapi.json` is the OpenAPI 3.1 description of the Sure Formation Partner API (live `https://api.sureformation.co.uk/v1`, sandbox `https://api-sandbox.sureformation.co.uk/v1`). The official [PHP](https://github.com/Sureformation/sureformation-php) and [Node](https://github.com/Sureformation/sureformation-node) libraries and the [Postman collection](https://github.com/Sureformation/sureformation-postman) are built against it.

## Use it

Import `openapi.json` into any OpenAPI tool (Swagger UI, Redoc, Stoplight, Postman, Insomnia) or point a code generator at the raw file:

```
https://raw.githubusercontent.com/Sureformation/sureformation-openapi/main/openapi.json
```

## Authentication

`Authorization: Bearer <key>`. An `sf_test_...` key is the sandbox and an `sf_live_...` key is live, each with its own host. Errors are `application/problem+json`; POSTs that create or charge need an `Idempotency-Key`.

## About this repository

This repository is a read-only mirror of `sdks/spec` in the main Sure Formation repository. The file is exported from the application (`php artisan scramble:export --path=sdks/spec/openapi.json`), so edits made here are not kept unless they are ported to the main repository. See `CONTRIBUTING.md`.

## License

MIT, see `LICENSE`.
