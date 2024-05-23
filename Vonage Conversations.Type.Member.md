[**Vonage Conversations**](Vonage%20Conversations/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Conversations](Vonage%20Conversations/README.md) / Member

# Type alias: Member

> **Member**: `object`

Type representing a member in a conversation.

## Type declaration

### channel?

> `optional` **channel**: [`AnyChannel`](Vonage%20Conversations.Type.AnyChannel.md)

The channel associated with the member.

### conversationId?

> `optional` **conversationId**: `string`

### id?

> `optional` **id**: `string`

The unique ID of the member.

### initiator?

> `optional` **initiator**: [`InitiatorJoined`](Vonage%20Conversations.Type.InitiatorJoined.md) \| [`InitiatorInvited`](Vonage%20Conversations.Type.InitiatorInvited.md)

The initiator of the member's joining.

### invitedBy

> **invitedBy**: `string`

The user who invited the member.

### knockingId

> **knockingId**: `string`

The knocking ID for the member.

### media?

> `optional` **media**: `object`

Media-related information for the member.

### media.audio

> **audio**: `boolean`

Indicates whether audio is active.

### media.audioSettings

> **audioSettings**: [`AudioSettings`](Vonage%20Conversations.Type.AudioSettings.md)

Audio settings for the member.

### state?

> `optional` **state**: [`MemberState`](Vonage%20Conversations.Enumeration.MemberState.md)

The state of the member (INVITED, JOINED, LEFT, UNKNOWN).

### timestamp?

> `optional` **timestamp**: `object`

Timestamps for various states of the member.

### timestamp.invited

> **invited**: `string`

Timestamp when the member was invited.

### timestamp.joined

> **joined**: `string`

Timestamp when the member joined.

### timestamp.left

> **left**: `string`

Timestamp when the member left.

### user

> **user**: [`UserType`](Vonage%20Users.Type.UserType.md)

The user associated with the member.

#### Remarks

Either the user id or name is required.

## Source

[conversations/lib/types/member.ts:46](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/types/member.ts#L46)
