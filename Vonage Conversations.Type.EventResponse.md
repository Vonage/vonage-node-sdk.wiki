[**Vonage Conversations**](Vonage%20Conversations/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Conversations](Vonage%20Conversations/README.md) / EventResponse

# Type alias: EventResponse

> **EventResponse**: `object` & `Omit`\<[`Event`](Vonage%20Conversations.Type.Event.md), `"fromUser"` \| `"body"` \| `"fromMember"`\> & [`APILinks`](Vonage%20Server%20Client.Type.APILinks.md)

## Type declaration

### \_embedded

> **\_embedded**: `object`

### \_embedded.from\_member

> **from\_member**: `object`

### \_embedded.from\_member.id

> **id**: `string`

### \_embedded.from\_user

> **from\_user**: [`EventUserResponse`](Vonage%20Conversations.Type.EventUserResponse.md)

### body

> **body**: [`AnyMessageBodyResponse`](Vonage%20Conversations.Type.AnyMessageBodyResponse.md)

## Source

[conversations/lib/types/responses/eventResponse.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/types/responses/eventResponse.ts#L18)
