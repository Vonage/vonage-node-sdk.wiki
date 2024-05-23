[**Vonage Conversations**](Vonage%20Conversations/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Conversations](Vonage%20Conversations/README.md) / UpdateMemberParameters

# Type alias: UpdateMemberParameters

> **UpdateMemberParameters**: `object`

Parameters for updating a member.

## Type declaration

### from

> **from**: `string`

Member ID of who is making the update.

### reason?

> `optional` **reason**: `object`

The reason for the update.

### reason.code

> **code**: `string`

The reason code.

### reason.text

> **text**: `string`

The reason text.

### state

> **state**: [`LEFT`](Vonage%20Conversations.Enumeration.MemberState.md#left) \| [`JOINED`](Vonage%20Conversations.Enumeration.MemberState.md#joined)

The new state to public set

Setting to `MemberState.LEFT` will remove the member from the `reason` is
required when setting to `MemberState.JOINED`

## Source

[conversations/lib/types/parameters/updateMemberParameters.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/types/parameters/updateMemberParameters.ts#L6)
