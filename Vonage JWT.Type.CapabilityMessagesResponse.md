[**Vonage JWT**](Vonage%20JWT/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage JWT](Vonage%20JWT/README.md) / CapabilityMessagesResponse

# Type alias: CapabilityMessagesResponse

> **CapabilityMessagesResponse**: `object` & `Omit`\<[`CapabilityMessages`](Vonage%20JWT.Type.CapabilityMessages.md), `"version"` \| `"webhooks"` \| `"authenticateInboundMedia"`\>

Represents the response for messages-related capabilities configuration.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`

## Type declaration

### authenticate\_inbound\_media

> **authenticate\_inbound\_media**: `boolean`

Whether to authenticate inbound media for messages.

### webhooks

> **webhooks**: `object`

Webhook configuration for messages-related events.

### webhooks.inbound\_url

> **inbound\_url**: [`CapabilityWebhookResponse`](Vonage%20JWT.Type.CapabilityWebhookResponse.md)

Webhook for inbound messages.

### webhooks.status\_url

> **status\_url**: [`CapabilityWebhookResponse`](Vonage%20JWT.Type.CapabilityWebhookResponse.md)

Webhook for events related to message status.

## Source

[applications/lib/types/Response/CapabilityMessagesResponse.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/applications/lib/types/Response/CapabilityMessagesResponse.ts#L11)
