[**Vonage Conversations**](Vonage%20Conversations/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Conversations](Vonage%20Conversations/README.md) / InitiatorJoined

# Type alias: InitiatorJoined

> **InitiatorJoined**: `object`

Type representing the joined initiator.

## Type declaration

### joined

> **joined**: `object`

Details about the initiator when the member joined.

### joined.isSystem

> **isSystem**: `boolean`

true if the user was invited by an admin JWT

### joined.memberId

> **memberId**: `string`

The member ID of the initiator.

### joined.userId

> **userId**: `string`

The user ID of the initiator.

## Source

[conversations/lib/types/member.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/types/member.ts#L9)
