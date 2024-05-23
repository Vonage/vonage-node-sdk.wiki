[**Vonage Auth**](Vonage%20Auth/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Auth](Vonage%20Auth/README.md) / AuthParams

# Type alias: AuthParams

> **AuthParams**: `object`

Represents the authentication parameters required for API requests.

## Type declaration

### apiKey?

> `optional` **apiKey**: `string` \| `null`

The API key used to authenticate requests. It may be omitted if using JWT
or signature authentication. This value can be found in your Vonage
Developer Dashboard.

### apiSecret?

> `optional` **apiSecret**: `string` \| `null`

The API secret used to authenticate requests. It may be omitted if using
JWT or signature authentication. This value can be found in your Vonage
Developer Dashboard.

### applicationId?

> `optional` **applicationId**: `string` \| `null`

The application ID used in conjunction with the private key for JWT
authentication. It may be omitted if using API key/secret or signature
authentication. This value can be found in your Vonage Developer Dashboard.

### jwtOptions?

> `optional` **jwtOptions**: [`GeneratorOptions`](Vonage%20JWT.Type.GeneratorOptions.md)

Options for generating JWTs, including the JWT issuer (application ID)
and subject (user ID).

### privateKey?

> `optional` **privateKey**: `string` \| `Buffer` \| `null`

The private key used for JWT authentication. It can be provided as a string
(read from a file) or as a Buffer (opened directly from a file). This key
is downloaded when you create an application in your Vonage Developer
Dashboard and may be omitted if using API key/secret or signature
authentication.

### signature?

> `optional` **signature**: [`SignedHashParams`](Vonage%20Auth.Type.SignedHashParams.md) \| `null`

An object containing parameters for signature authentication, including the
secret and algorithm. It may be omitted if using API key/secret or JWT
authentication.

## Source

[packages/auth/lib/types/AuthParams.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/auth/lib/types/AuthParams.ts#L7)
