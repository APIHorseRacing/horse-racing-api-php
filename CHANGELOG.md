# Changelog

## 1.0.0

- The first release on Packagist: `composer require apihorseracing/horse-racing-api-php`.
- Calls now go to the right address. Before, `/v1` was sent twice and every call failed.
- An error now arrives as an `ApiException`. Before, it stopped the script.
- `$e->errorCode` holds the API's own code.
- New: `resultsYesterday()`.
