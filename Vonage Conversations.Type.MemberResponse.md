[**Vonage Conversations**](Vonage%20Conversations/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Conversations](Vonage%20Conversations/README.md) / MemberResponse

# Type alias: MemberResponse

> **MemberResponse**: `object` & [`APILinks`](Vonage%20Server%20Client.Type.APILinks.md)

A Mmbmer as its returned from the API

## Type declaration

### \_embedded

> **\_embedded**: `object`

### \_embedded.user

> **user**: [`MemberUserResponse`](Vonage%20Conversations.Type.MemberUserResponse.md)

The matching user for this member.

### channel

> **channel**: [`AnyChannel`](Vonage%20Conversations.Type.AnyChannel.md)

The channel associated with the member.

### id

> **id**: `string`

The member's id

### initiator

> **initiator**: [`InitiatorJoinedResponse`](Vonage%20Conversations.Type.InitiatorJoinedResponse.md) \| [`InitiatorInvitedResponse`](Vonage%20Conversations.Type.InitiatorInvitedResponse.md)

The initiator of the member's joining.

### invited\_by

> **invited\_by**: `string`

The user who invited the member.

### knocking\_id

> **knocking\_id**: `string`

The knocking ID for the member.

### media

> **media**: `object`

Media-related information for the member.

### media.audio

> **audio**: `boolean`

Indicates whether audio is active.

### media.audio\_settings

> **audio\_settings**: [`AudioSettingsResponse`](Vonage%20Conversations.Type.AudioSettingsResponse.md)

Audio settings for the member.

### state

> **state**: [`MemberState`](Vonage%20Conversations.Enumeration.MemberState.md)

The member's state

### timestamp

> **timestamp**: `object`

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

## Source

[conversations/lib/types/responses/memberResponse.ts:71](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/types/responses/memberResponse.ts#L71)
