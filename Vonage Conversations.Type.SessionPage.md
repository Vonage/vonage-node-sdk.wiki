[**Vonage Conversations**](Vonage%20Conversations/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Conversations](Vonage%20Conversations/README.md) / SessionPage

# Type alias: SessionPage

> **SessionPage**: `object`

## Type declaration

### links?

> `optional` **links**: `Record`\<`string`, [`APILink`](Vonage%20Server%20Client.Type.APILink.md)\>

HAL links for the page.

### pageSize

> **pageSize**: `number`

The number of items in the page.

### sessions

> **sessions**: [`Session`](Vonage%20Conversations.Type.Session.md)[]

Sessions in the page.

## Source

[conversations/lib/types/sessionPage.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/types/sessionPage.ts#L4)
