[**Vonage Accounts**](Vonage%20Accounts/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Accounts](Vonage%20Accounts/README.md) / ListAPISecretsResponse

# Type alias: ListAPISecretsResponse

> **ListAPISecretsResponse**: [`APILinks`](Vonage%20Server%20Client.Type.APILinks.md) & `object`

Represents the response structure when listing API secrets.

## Remarks

Many of the Vonage APIs are accessed using an API key and secret. It is recommended that you
change or "rotate" your secrets from time to time for security purposes. This section provides
the API interface for achieving this. Note: to work on secrets for your secondary accounts,
you may authenticate with your primary credentials and supply the secondary API keys as URL
parameters to these API endpoints.

## Type declaration

### \_embedded

> **\_embedded**: `object`

Contains the embedded secrets information.

### \_embedded.secrets

> **secrets**: [`APISecretResponse`](Vonage%20Accounts.Type.APISecretResponse.md)[]

An array of API secrets.

#### See

[APISecretResponse](Vonage%20Accounts.Type.APISecretResponse.md)

## Source

[accounts/lib/types/Response/ListAPISecretsResponse.ts:16](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/accounts/lib/types/Response/ListAPISecretsResponse.ts#L16)
