[**Vonage Conversations**](Vonage%20Conversations/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Conversations](Vonage%20Conversations/README.md) / MessageMemberBody

# Type alias: MessageMemberBody

> **MessageMemberBody**: `object` & `Omit`\<[`Member`](Vonage%20Conversations.Type.Member.md), `"status"` \| `"id"` \| `"conversationId"`\> & `Omit`\<[`UpdateMemberParameters`](Vonage%20Conversations.Type.UpdateMemberParameters.md), `"state"` \| `"from"`\>

## Type declaration

### audio?

> `optional` **audio**: `boolean`

Audio Message

### memberId

> **memberId**: `string`

Member ID

## Source

[conversations/lib/types/messageMemberBody.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/types/messageMemberBody.ts#L4)
