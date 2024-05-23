[**Vonage Messages**](Vonage%20Messages/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Messages](Vonage%20Messages/README.md) / MessageSuccessResponse

# Type alias: MessageSuccessResponse

> **MessageSuccessResponse**: `object`

Represents a successful response received when sending a message.

This type includes a `message_uuid` field, which is a unique identifier for the sent message.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`

## Type declaration

### message\_uuid

> **message\_uuid**: `string`

A unique identifier for the sent message.

## Source

[messages/lib/types/Responses/MessageSuccessResponse.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/types/Responses/MessageSuccessResponse.ts#L12)
