[**Vonage Voice**](Vonage%20Voice/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Voice](Vonage%20Voice/README.md) / CreateOutboundCallResponse

# Type alias: CreateOutboundCallResponse

> **CreateOutboundCallResponse**: `object` & `Omit`\<[`BasicCallDetail`](Vonage%20Voice.Type.BasicCallDetail.md), `"conversationUUID"`\>

Represents the response for creating an outbound call, including the conversation UUID and basic call details.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

## Type declaration

### conversation\_uuid

> **conversation\_uuid**: `string`

The UUID of the conversation associated with the outbound call.

## Source

[voice/lib/types/Responses/CreateOutboundCallResponse.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/types/Responses/CreateOutboundCallResponse.ts#L10)
