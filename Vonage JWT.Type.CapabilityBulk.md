[**Vonage JWT**](Vonage%20JWT/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage JWT](Vonage%20JWT/README.md) / CapabilityBulk

# Type alias: CapabilityBulk

> **CapabilityBulk**: `object`

Represents a bulk capability configuration containing webhooks.

## Type declaration

### webhooks

> **webhooks**: `object`

Webhook configuration for proactive-connect related events.

### webhooks.listStatusUrl

> **listStatusUrl**: [`CapabilityWebhook`](Vonage%20JWT.Type.CapabilityWebhook.md)

URL for listing status related to bulk operations.

### webhooks.runStatusUrl

> **runStatusUrl**: [`CapabilityWebhook`](Vonage%20JWT.Type.CapabilityWebhook.md)

URL for running status related to bulk operations.

## Source

[applications/lib/types/CapabilityBulk.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/applications/lib/types/CapabilityBulk.ts#L6)
