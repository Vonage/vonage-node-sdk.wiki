[**Vonage JWT**](Vonage%20JWT/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage JWT](Vonage%20JWT/README.md) / CapabilityMessages

# Type alias: CapabilityMessages

> **CapabilityMessages**: `object`

Represents a configuration for messaging capabilities.

## Type declaration

### authenticateInboundMedia

> **authenticateInboundMedia**: `boolean`

Whether to authenticate inbound media.

### version

> **version**: `"v1"` \| `"v0.1"`

The version of messaging capabilities ('v1' or 'v0.1').

### webhooks

> **webhooks**: `object`

Webhook configuration for inbound messages.

### webhooks.inboundUrl

> **inboundUrl**: [`CapabilityWebhook`](Vonage%20JWT.Type.CapabilityWebhook.md)

URL for handling inbound messages.

### webhooks.statusUrl

> **statusUrl**: [`CapabilityWebhook`](Vonage%20JWT.Type.CapabilityWebhook.md)

URL for handling message status events.

## Source

[applications/lib/types/CapabilityMessages.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/applications/lib/types/CapabilityMessages.ts#L6)
