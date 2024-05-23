[**Vonage JWT**](Vonage%20JWT/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage JWT](Vonage%20JWT/README.md) / AnswerUrlResponse

# Type alias: AnswerUrlResponse

> **AnswerUrlResponse**: `object` & [`CapabilityWebhookResponse`](Vonage%20JWT.Type.CapabilityWebhookResponse.md)

Answer URL configuration response

## See

[AnswerCallbackUrl](Vonage%20JWT.Type.AnswerCallbackUrl.md)

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`

## Type declaration

### connect\_timeout?

> `optional` **connect\_timeout**: `number`

Connection timeout in milliseconds.

### socket\_timeout?

> `optional` **socket\_timeout**: `number`

Socket timeout in milliseconds.

## Source

[applications/lib/types/Response/CapabilityVoiceResponse.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/applications/lib/types/Response/CapabilityVoiceResponse.ts#L33)
