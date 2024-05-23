[**Vonage Messages**](Vonage%20Messages/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Messages](Vonage%20Messages/README.md) / WhatsAppFileParams

# Type alias: WhatsAppFileParams

> **WhatsAppFileParams**: `object` & [`WhatsAppParams`](Vonage%20Messages.Type.WhatsAppParams.md)

Represents a WhatsApp file message type.

## Type declaration

### file

> **file**: `object` & [`MessageFileType`](Vonage%20Messages.Type.MessageFileType.md)

The file attachment content.

#### Type declaration

##### caption?

> `optional` **caption**: `string`

An optional caption to accompany the file.

##### name?

> `optional` **name**: `string`

Optional parameter that specifies the name of the file being sent. If not
included, the value for caption will be used as the file name. If neither
name or caption are included, the file name will be parsed from the url.

## Source

[messages/lib/types/Channels/WhatsApp/WhatsAppFileParams.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/types/Channels/WhatsApp/WhatsAppFileParams.ts#L9)
