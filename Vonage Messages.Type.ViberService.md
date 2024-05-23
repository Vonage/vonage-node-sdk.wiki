[**Vonage Messages**](Vonage%20Messages/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Messages](Vonage%20Messages/README.md) / ViberService

# Type alias: ViberService

> **ViberService**: `object`

Represents parameters for a Viber service message.

## Type declaration

### category

> **category**: [`ViberCategory`](Vonage%20Messages.Enumeration.ViberCategory.md)

The category of the Viber service message.

### ttl

> **ttl**: `number`

The time-to-live (TTL) of the message to be delivered in seconds.
If the message is not delivered within this time, it will be deleted.

### type

> **type**: `string`

The Viber-specific type definition.
To use "template," please contact your Vonage Account Manager to set up templates.
To find out more, please visit the product page.

## Source

[messages/lib/types/Channels/Viber/ViberService.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/types/Channels/Viber/ViberService.ts#L9)
