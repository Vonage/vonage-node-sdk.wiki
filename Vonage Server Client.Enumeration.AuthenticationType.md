[**Vonage Server Client**](Vonage%20Server%20Client/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Server Client](Vonage%20Server%20Client/README.md) / AuthenticationType

# Enumeration: AuthenticationType

Enum representing the different types of authentication methods
supported by the Vonage APIs.

## Enumeration Members

### BASIC

> **BASIC**: `"basic"`

#### Description

Basic authentication using a base64-encoded string.

#### Source

[packages/server-client/lib/enums/AuthenticationType.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/server-client/lib/enums/AuthenticationType.ts#L9)

***

### JWT

> **JWT**: `"jwt"`

#### Description

JSON Web Token (JWT) authentication.

#### Source

[packages/server-client/lib/enums/AuthenticationType.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/server-client/lib/enums/AuthenticationType.ts#L14)

***

### ~~KEY\_SECRET~~

> **KEY\_SECRET**: `"key_secret"`

#### Description

Authentication using both API key and secret in the request body.

#### Deprecated

This method is deprecated.

#### Source

[packages/server-client/lib/enums/AuthenticationType.ts:20](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/server-client/lib/enums/AuthenticationType.ts#L20)

***

### QUERY\_KEY\_SECRET

> **QUERY\_KEY\_SECRET**: `"query_key_secret"`

#### Description

Authentication using API key and secret in the query parameters.

#### Source

[packages/server-client/lib/enums/AuthenticationType.ts:25](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/server-client/lib/enums/AuthenticationType.ts#L25)

***

### SIGNATURE

> **SIGNATURE**: `"signature"`

#### Description

HMAC signature-based authentication.

#### Source

[packages/server-client/lib/enums/AuthenticationType.ts:30](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/server-client/lib/enums/AuthenticationType.ts#L30)
