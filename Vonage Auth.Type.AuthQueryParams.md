[**Vonage Auth**](Vonage%20Auth/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Auth](Vonage%20Auth/README.md) / AuthQueryParams

# Type alias: ~~AuthQueryParams~~

> **AuthQueryParams**: `object`

Represents the query parameters used for API request authentication.

## Deprecated

This method of authentication, using API credentials in query
    parameters, is outdated and not recommended due to security concerns.
    Consider using more secure authentication methods, such as JWT or
    signature authentication.

## Type declaration

### ~~api\_key~~

> **api\_key**: `string`

The API key used to authenticate requests. This value can be found in your
Vonage Developer Dashboard.

### ~~api\_secret~~

> **api\_secret**: `string`

The API secret used to authenticate requests. This value can also be found
in your Vonage Developer Dashboard.

## Source

[packages/auth/lib/types/AuthQueryParams.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/auth/lib/types/AuthQueryParams.ts#L9)
