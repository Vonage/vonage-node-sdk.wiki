[**Vonage JWT**](Vonage%20JWT/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage JWT](Vonage%20JWT/README.md) / CapabilityWebhookResponse

# Type alias: CapabilityWebhookResponse

> **CapabilityWebhookResponse**: `object` & `Omit`\<[`CapabilityWebhook`](Vonage%20JWT.Type.CapabilityWebhook.md), `"httpMethod"`\>

Represents the response for a capability webhook configuration.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`

## See

[CapabilityWebhook](Vonage%20JWT.Type.CapabilityWebhook.md)

## Type declaration

### http\_method

> **http\_method**: `"POST"` \| `"GET"`

The HTTP method to be used when sending data to the webhook endpoint. It can be either 'POST' or 'GET'.

## Source

[applications/lib/types/Response/CapabilityWebhookResponse.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/applications/lib/types/Response/CapabilityWebhookResponse.ts#L12)
