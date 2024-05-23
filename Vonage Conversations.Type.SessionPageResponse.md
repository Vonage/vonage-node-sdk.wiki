[**Vonage Conversations**](Vonage%20Conversations/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Conversations](Vonage%20Conversations/README.md) / SessionPageResponse

# Type alias: SessionPageResponse

> **SessionPageResponse**: `object` & [`APILinks`](Vonage%20Server%20Client.Type.APILinks.md)

## Type declaration

### \_embedded

> **\_embedded**: `object`

HAL Page response

### \_embedded.sessions

> **sessions**: [`SessionResponse`](Vonage%20Conversations.Type.SessionResponse.md)[]

The sessions in the page.

### page\_size

> **page\_size**: `number`

Number of members in the page.

## Source

[conversations/lib/types/responses/sessionPageResponse.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/types/responses/sessionPageResponse.ts#L4)
