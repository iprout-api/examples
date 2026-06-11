# IPRout Examples

Official code examples for integrating with the IPRout GeoIP and ASN API.

IPRout provides developer-friendly IP intelligence including:


- GeoIP lookup
- ASN lookup
- Country information
- Network ownership information

## Quick Start

### cURL

```bash
curl \
  -H "Authorization: Bearer YOUR_API_KEY" \
  https://api.iprout.com/ip/8.8.8.8
```

Example response:

```json
{
  "ip": "8.8.8.8",
  "country": "US",
  "country_name": "United States",
  "asn": 15169,
  "organization": "Google LLC"
}
```

## Available Examples

### cURL

Simple command-line examples.

```text
curl/
```

### Laravel

Laravel HTTP Client integration examples.

```text
laravel/
```

### Node.js

Node.js examples using fetch or axios.

```text
nodejs/
```

### Python

Python examples using requests.

```text
python/
```

## Documentation

https://iprout.com/docs

## OpenAPI Specification

https://iprout.com/docs/openapi.json

## Website

https://iprout.com

## Support

support@iprout.com

## License

MIT
