[**Vonage Messages**](Vonage%20Messages/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Messages](Vonage%20Messages/README.md) / WhatsAppCustomRequest

# Type alias: WhatsAppCustomRequest

> **WhatsAppCustomRequest**: `object`

Represents a request for sending a custom message via the WhatsApp channel.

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

### custom

> **custom**: `Record`\<`string`, `unknown`\>

The custom content of the message as a record of unknown type.

### from

> **from**: `string`

The sender's identifier.

### message\_type

> **message\_type**: `"custom"`

The type of the message, which is 'custom' for a custom message.

### to

> **to**: `string`

The recipient's identifier.

## Source

[messages/lib/types/Requests/WhatsAppCustomRequest.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/types/Requests/WhatsAppCustomRequest.ts#L11)
