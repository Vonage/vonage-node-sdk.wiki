[**Vonage JWT**](Vonage%20JWT/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage JWT](Vonage%20JWT/README.md) / CapabilityRTCResponse

# Type alias: CapabilityRTCResponse

> **CapabilityRTCResponse**: `object`

Represents the response for RTC-related capabilities configuration.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`

## Type declaration

### leg\_persistence\_time

> **leg\_persistence\_time**: `number`

The leg persistence time for RTC events.

### signed\_callbacks

> **signed\_callbacks**: `boolean`

Whether to use signed webhooks for RTC events.

### webhooks

> **webhooks**: `object`

Webhook configuration for RTC events.

### webhooks.event\_url

> **event\_url**: [`CapabilityWebhookResponse`](Vonage%20JWT.Type.CapabilityWebhookResponse.md)

Webhook for events related to RTC.

## Source

[applications/lib/types/Response/CapabilityRTCResponse.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/applications/lib/types/Response/CapabilityRTCResponse.ts#L10)
