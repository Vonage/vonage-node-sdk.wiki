[**Vonage Accounts**](Vonage%20Accounts/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Accounts](Vonage%20Accounts/README.md) / APISecretResponse

# Type alias: APISecretResponse

> **APISecretResponse**: [`APILinks`](Vonage%20Server%20Client.Type.APILinks.md) & `object`

Represents the response structure for an individual API secret.

## Remarks

Many of the Vonage APIs are accessed using an API key and secret. It is recommended to manage
and occasionally rotate these secrets for security purposes. This structure provides details
for a single API secret.

## See

[APILinks](Vonage%20Server%20Client.Type.APILinks.md)

## Type declaration

### created\_at

> **created\_at**: `string`

The timestamp indicating when the API secret was created.

### id

> **id**: `string`

The unique identifier for the API secret.

## Source

[accounts/lib/types/Response/APISecretResponse.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/accounts/lib/types/Response/APISecretResponse.ts#L13)
