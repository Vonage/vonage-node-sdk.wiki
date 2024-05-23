[**Vonage Voice**](Vonage%20Voice/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Voice](Vonage%20Voice/README.md) / UpdateCallResponse

# Type alias: UpdateCallResponse

> **UpdateCallResponse**: `object`

Represents the response for updating a call, including a message and the UUID of the call.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

## Type declaration

### message

> **message**: `string`

A message associated with the call update response.

### uuid

> **uuid**: `string`

The UUID of the call that was updated.

## Source

[voice/lib/types/Responses/UpdateCallResponse.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/types/Responses/UpdateCallResponse.ts#L8)
