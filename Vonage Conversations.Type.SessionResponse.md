[**Vonage Conversations**](Vonage%20Conversations/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Conversations](Vonage%20Conversations/README.md) / SessionResponse

# Type alias: SessionResponse

> **SessionResponse**: `object` & `Omit`\<[`Session`](Vonage%20Conversations.Type.Session.md), `"user"`\>

A session as its returned from the API

## Type declaration

### \_embedded

> **\_embedded**: `object`

### \_embedded.api\_key

> **api\_key**: `string`

API Key for the session.

### \_embedded.user

> **user**: [`SessionUser`](Vonage%20Conversations.Type.SessionUser.md)

The matching user for this member.

## Source

[conversations/lib/types/responses/sessionResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/types/responses/sessionResponse.ts#L6)
