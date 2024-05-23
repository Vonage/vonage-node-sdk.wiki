[**Vonage JWT**](Vonage%20JWT/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage JWT](Vonage%20JWT/README.md) / CapabilityBulkResponse

# Type alias: CapabilityBulkResponse

> **CapabilityBulkResponse**: `object`

Represents the response for bulk-related capabilities configuration.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`

## Type declaration

### webhooks

> **webhooks**: `object`

Webhook configuration for bulk events.

### webhooks.list\_status\_url

> **list\_status\_url**: [`CapabilityWebhookResponse`](Vonage%20JWT.Type.CapabilityWebhookResponse.md)

Webhook for events related to bulk list status.

### webhooks.run\_status\_url

> **run\_status\_url**: [`CapabilityWebhookResponse`](Vonage%20JWT.Type.CapabilityWebhookResponse.md)

Webhook for events related to bulk run status.

## Source

[applications/lib/types/Response/CapabilityBulkResponse.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/applications/lib/types/Response/CapabilityBulkResponse.ts#L10)
