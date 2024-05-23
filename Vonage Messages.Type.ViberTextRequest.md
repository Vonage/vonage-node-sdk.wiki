[**Vonage Messages**](Vonage%20Messages/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Messages](Vonage%20Messages/README.md) / ViberTextRequest

# Type alias: ViberTextRequest

> **ViberTextRequest**: `object`

Represents a request for sending a text message via the Viber Service channel.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

## Type declaration

### channel

> **channel**: `"viber_service"`

The channel through which the message will be sent, which is 'viber_service' for Viber Service.

### client\_ref

> **client\_ref**: `string`

A client-defined reference string for the message.

### from

> **from**: `string`

The sender's identifier.

### message\_type

> **message\_type**: `"text"`

The type of the message, which is 'text' for a text message.

### text

> **text**: `string`

The text content of the message.

### to

> **to**: `string`

The recipient's identifier.

### viber\_service

> **viber\_service**: [`ViberService`](Vonage%20Messages.Type.ViberService.md)

The Viber service configuration.

## Source

[messages/lib/types/Requests/ViberTextRequest.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/types/Requests/ViberTextRequest.ts#L13)
