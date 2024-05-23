[**Vonage Messages**](Vonage%20Messages/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Messages](Vonage%20Messages/README.md) / WhatsAppTemplateRequest

# Type alias: WhatsAppTemplateRequest

> **WhatsAppTemplateRequest**: `object`

Represents a request for sending a template message via the WhatsApp channel.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

## Type declaration

### channel

> **channel**: `"whatsapp"`

The channel through which the message will be sent, which is 'whatsapp' for WhatsApp.

### client\_ref

> **client\_ref**: `string`

A client-defined reference string for the message.

### from

> **from**: `string`

The sender's identifier.

### message\_type

> **message\_type**: `"template"`

The type of the message, which is 'template' for a template message.

### template

> **template**: [`WhatsAppTemplateType`](Vonage%20Messages.Type.WhatsAppTemplateType.md)

The template content of the message, including the template type.

### to

> **to**: `string`

The recipient's identifier.

### whatsapp

> **whatsapp**: [`WhatsAppPolicyType`](Vonage%20Messages.Type.WhatsAppPolicyType.md)

The policy and locale settings for sending the WhatsApp template message.

## Source

[messages/lib/types/Requests/WhatsAppTemplateRequest.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/types/Requests/WhatsAppTemplateRequest.ts#L13)
