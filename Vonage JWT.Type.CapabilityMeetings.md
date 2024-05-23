[**Vonage JWT**](Vonage%20JWT/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage JWT](Vonage%20JWT/README.md) / CapabilityMeetings

# Type alias: CapabilityMeetings

> **CapabilityMeetings**: `object`

Represents the meetings-related capabilities configuration for an application.

## Type declaration

### webhooks

> **webhooks**: `object`

Webhook configuration for meetings-related events.

### webhooks.recordingChanged

> **recordingChanged**: [`CapabilityWebhook`](Vonage%20JWT.Type.CapabilityWebhook.md)

Webhook for events related to changes in meeting recording.

### webhooks.roomChanged

> **roomChanged**: [`CapabilityWebhook`](Vonage%20JWT.Type.CapabilityWebhook.md)

Webhook for events related to changes in meeting rooms.

### webhooks.sessionChanged

> **sessionChanged**: [`CapabilityWebhook`](Vonage%20JWT.Type.CapabilityWebhook.md)

Webhook for events related to changes in meeting sessions.

## Source

[applications/lib/types/CapabilityMeetings.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/applications/lib/types/CapabilityMeetings.ts#L6)
