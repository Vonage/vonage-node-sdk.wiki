[**Vonage Conversations**](Vonage%20Conversations/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Conversations](Vonage%20Conversations/README.md) / CreateMemberRequest

# Type alias: CreateMemberRequest

> **CreateMemberRequest**: `object`

A Member as its sent to the API

## Type declaration

### channel

> **channel**: [`AnyChannel`](Vonage%20Conversations.Type.AnyChannel.md)

The channel associated with the member.

### from

> **from**: `string`

The user who invited the member.

### knocking\_id

> **knocking\_id**: `string`

The knocking ID for the member.

### media

> **media**: `object`

Media-related information for the member.

### media.audio

> **audio**: `boolean`

Indicates whether the member has audio.

### media.audio\_settings

> **audio\_settings**: [`AudioSettingsRequest`](Vonage%20Conversations.Type.AudioSettingsRequest.md)

Audio settings for the member.

### member\_id\_inviting

> **member\_id\_inviting**: `string`

The member who invited the member.

### state

> **state**: [`MemberState`](Vonage%20Conversations.Enumeration.MemberState.md)

The member's state

### user

> **user**: `object`

The matching user for this member.

### user.id

> **id**: `string`

The user's ID.

### user.name

> **name**: `string`

The user's name.

## Source

[conversations/lib/types/requests/createMemberRequest.ts:29](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/types/requests/createMemberRequest.ts#L29)
