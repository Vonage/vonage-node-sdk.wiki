[**Vonage JWT**](Vonage%20JWT/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage JWT](Vonage%20JWT/README.md) / CapabilityVerify

# Type alias: CapabilityVerify

> **CapabilityVerify**: `object`

Represents a configuration for verification capabilities.

## Type declaration

### version

> **version**: `"v2"`

The version of verification capabilities ('v2').

### webhooks

> **webhooks**: `object`

Webhook configuration for verification status events.

### webhooks.statusUrl

> **statusUrl**: [`CapabilityWebhook`](Vonage%20JWT.Type.CapabilityWebhook.md)

URL for handling verification status events.

## Source

[applications/lib/types/CapabilityVerify.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/applications/lib/types/CapabilityVerify.ts#L6)
