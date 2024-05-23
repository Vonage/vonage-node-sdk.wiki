[**Vonage Voice**](Vonage%20Voice/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Voice](Vonage%20Voice/README.md) / CallResult

# Type alias: CallResult

> **CallResult**: `object`

Represents the result of a call, including the UUID, status, direction (inbound or outbound), and conversation UUID.

## Type declaration

### conversationUUID

> **conversationUUID**: `string`

The UUID associated with the conversation related to the call.

### direction

> **direction**: `"inbound"` \| `"outbound"`

The direction of the call, specifying whether it is inbound or outbound.

### status

> **status**: [`CallStatus`](Vonage%20Voice.Enumeration.CallStatus.md)

The status of the call, indicating its current state or outcome.

### uuid

> **uuid**: `string`

The universally unique identifier (UUID) associated with the call.

## Source

[voice/lib/types/CallResult.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/types/CallResult.ts#L6)
