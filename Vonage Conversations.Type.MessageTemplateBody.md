[**Vonage Conversations**](Vonage%20Conversations/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Conversations](Vonage%20Conversations/README.md) / MessageTemplateBody

# Type alias: MessageTemplateBody

> **MessageTemplateBody**: `object`

## Type declaration

### messageType

> **messageType**: [`TEMPLATE`](Vonage%20Conversations.Enumeration.EventMessageType.md#template)

Message type

### template

> **template**: `object`

Message template

### template.name

> **name**: `string`

Template name

### template.parameters

> **parameters**: `unknown`[]

Template parameters

### template.whatsapp

> **whatsapp**: `object`

Whatsapp settings

### template.whatsapp.locale

> **locale**: `string`

Template locale

### template.whatsapp.policy

> **policy**: `string`

Template policy

## Source

[conversations/lib/types/messageTemplateBody.ts:3](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/conversations/lib/types/messageTemplateBody.ts#L3)
