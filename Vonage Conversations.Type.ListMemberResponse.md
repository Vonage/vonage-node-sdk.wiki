[**Vonage Conversations**](Vonage%20Conversations/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Conversations](Vonage%20Conversations/README.md) / ListMemberResponse

# Type alias: ListMemberResponse

> **ListMemberResponse**: `object` & [`APILinks`](Vonage%20Server%20Client.Type.APILinks.md)

A Mmbmer as its returned from the API in the listMembers

## Type declaration

### \_embedded

> **\_embedded**: `object`

### \_embedded.user

> **user**: [`MemberUserResponse`](Vonage%20Conversations.Type.MemberUserResponse.md)

The matching user for this member.

### id

> **id**: `string`

The member's id

### state

> **state**: [`MemberState`](Vonage%20Conversations.Enumeration.MemberState.md)

The member's state

## Source

[conversations/lib/types/responses/listMemberResponse.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/types/responses/listMemberResponse.ts#L9)
