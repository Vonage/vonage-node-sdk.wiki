[**Vonage JWT**](Vonage%20JWT/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage JWT](Vonage%20JWT/README.md) / CapabilityRTC

# Type alias: CapabilityRTC

> **CapabilityRTC**: `object`

Represents a configuration for RTC (Real-Time Communication) capabilities.

## Type declaration

### legPersistenceTime

> **legPersistenceTime**: `number`

The leg persistence time for RTC in milliseconds.

### signedCallbacks

> **signedCallbacks**: `boolean`

Whether to use signed callbacks for RTC.

### webhooks

> **webhooks**: `object`

Webhook configuration for RTC events.

### webhooks.eventUrl

> **eventUrl**: [`CapabilityWebhook`](Vonage%20JWT.Type.CapabilityWebhook.md)

URL for handling RTC events.

## Source

[applications/lib/types/CapabilityRTC.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/applications/lib/types/CapabilityRTC.ts#L6)
