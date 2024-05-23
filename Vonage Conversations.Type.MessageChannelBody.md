[**Vonage Conversations**](Vonage%20Conversations/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Conversations](Vonage%20Conversations/README.md) / MessageChannelBody

# Type alias: MessageChannelBody

> **MessageChannelBody**: `object`

## Type declaration

### channel

> **channel**: `object`

Channel Details

### channel.from

> **from**: [`AnyChannel`](Vonage%20Conversations.Type.AnyChannel.md)

Channel is coming from user/type

### channel.to

> **to**: [`AnyChannel`](Vonage%20Conversations.Type.AnyChannel.md)

Channel is going to user/type

### headers

> **headers**: `Record`\<`string`, `string`\>

Message headers

### id

> **id**: `string`

Message ID

### type

> **type**: [`ChannelType`](Vonage%20Conversations.Enumeration.ChannelType.md)

Message Type

## Source

[conversations/lib/types/messageChannelBody.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/types/messageChannelBody.ts#L4)
