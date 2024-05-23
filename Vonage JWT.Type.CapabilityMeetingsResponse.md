[**Vonage JWT**](Vonage%20JWT/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage JWT](Vonage%20JWT/README.md) / CapabilityMeetingsResponse

# Type alias: CapabilityMeetingsResponse

> **CapabilityMeetingsResponse**: `object`

Represents the response for meetings-related capabilities configuration.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`

## Type declaration

### webhooks

> **webhooks**: `object`

Webhook configuration for meetings-related events.

### webhooks.recording\_changed

> **recording\_changed**: [`CapabilityWebhookResponse`](Vonage%20JWT.Type.CapabilityWebhookResponse.md)

Webhook for events related to changes in meeting recording.

### webhooks.room\_changed

> **room\_changed**: [`CapabilityWebhookResponse`](Vonage%20JWT.Type.CapabilityWebhookResponse.md)

Webhook for events related to changes in meeting rooms.

### webhooks.session\_changed

> **session\_changed**: [`CapabilityWebhookResponse`](Vonage%20JWT.Type.CapabilityWebhookResponse.md)

Webhook for events related to changes in meeting sessions.

## Source

[applications/lib/types/Response/CapabilityMeetingsResponse.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/applications/lib/types/Response/CapabilityMeetingsResponse.ts#L10)
