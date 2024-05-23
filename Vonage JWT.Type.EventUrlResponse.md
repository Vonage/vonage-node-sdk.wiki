[**Vonage JWT**](Vonage%20JWT/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage JWT](Vonage%20JWT/README.md) / EventUrlResponse

# Type alias: EventUrlResponse

> **EventUrlResponse**: `object` & [`CapabilityWebhookResponse`](Vonage%20JWT.Type.CapabilityWebhookResponse.md)

Event URL configuration response

## See

[EventCallbackUrl](Vonage%20JWT.Type.EventCallbackUrl.md)

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`

## Type declaration

### connectTimeout?

> `optional` **connectTimeout**: `number`

Connection timeout in milliseconds.

### socketTimeout?

> `optional` **socketTimeout**: `number`

Socket timeout in milliseconds.

## Source

[applications/lib/types/Response/CapabilityVoiceResponse.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/applications/lib/types/Response/CapabilityVoiceResponse.ts#L13)
