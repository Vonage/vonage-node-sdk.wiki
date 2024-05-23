[**Vonage JWT**](Vonage%20JWT/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage JWT](Vonage%20JWT/README.md) / CapabilityWebhook

# Type alias: CapabilityWebhook

> **CapabilityWebhook**: `object`

Represents the base properties for a capability webhook configuration.

## Type declaration

### address

> **address**: `string`

The URL endpoint to which the webhook data will be sent.

### httpMethod

> **httpMethod**: `"POST"` \| `"GET"`

The HTTP method to be used when sending data to the webhook endpoint.
It can be either 'POST' or 'GET'.

## Source

[applications/lib/types/CapabilityWebhook.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/applications/lib/types/CapabilityWebhook.ts#L4)
