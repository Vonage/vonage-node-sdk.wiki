[**Vonage JWT**](Vonage%20JWT/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage JWT](Vonage%20JWT/README.md) / CapabilityVerifyResponse

# Type alias: CapabilityVerifyResponse

> **CapabilityVerifyResponse**: `object` & `Omit`\<[`CapabilityVerify`](Vonage%20JWT.Type.CapabilityVerify.md), `"webhooks"`\>

Represents the response for verification-related capabilities configuration.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`

## Type declaration

### webhooks

> **webhooks**: `object`

Webhook configuration for verification events.

### webhooks.status\_url

> **status\_url**: [`CapabilityWebhookResponse`](Vonage%20JWT.Type.CapabilityWebhookResponse.md)

Webhook for events related to verification status.

## Source

[applications/lib/types/Response/CapabilityVerifyResponse.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/applications/lib/types/Response/CapabilityVerifyResponse.ts#L11)
