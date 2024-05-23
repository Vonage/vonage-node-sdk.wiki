[**Vonage Messages**](Vonage%20Messages/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Messages](Vonage%20Messages/README.md) / WhatsAppStickerUrlRequest

# Type alias: WhatsAppStickerUrlRequest

> **WhatsAppStickerUrlRequest**: `object`

Represents a request for sending a sticker message via the WhatsApp channel using a sticker URL.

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

> **message\_type**: `"sticker"`

The type of the message, which is 'sticker' for a sticker message.

### sticker

> **sticker**: `object`

The sticker content of the message, including the sticker URL.

### sticker.url

> **url**: `string`

The URL of the sticker to be sent.

### to

> **to**: `string`

The recipient's identifier.

## Source

[messages/lib/types/Requests/WhatsAppStickerUrlRequest.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/types/Requests/WhatsAppStickerUrlRequest.ts#L11)
