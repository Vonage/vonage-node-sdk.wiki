[**Vonage Voice**](Vonage%20Voice/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Voice](Vonage%20Voice/README.md) / CreateCallResponse

# Type alias: CreateCallResponse

> **CreateCallResponse**: `object`

Represents the response for creating a call, including the call's UUID, status, direction, and conversation UUID.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

## Type declaration

### conversation\_uuid

> **conversation\_uuid**: `string`

The UUID of the conversation associated with the call.

### direction

> **direction**: `string`

The direction of the call (e.g., "outbound" or "inbound").

### status

> **status**: `string`

The status of the created call.

### uuid

> **uuid**: `string`

The UUID of the created call.

## Source

[voice/lib/types/Responses/CreateCallResponse.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/types/Responses/CreateCallResponse.ts#L8)
