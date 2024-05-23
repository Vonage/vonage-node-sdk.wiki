[**Vonage Messages**](Vonage%20Messages/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Messages](Vonage%20Messages/README.md) / ViberFileRequest

# Type alias: ViberFileRequest

> **ViberFileRequest**: `object`

Represents a request for sending a file message via the Viber Service channel.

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

### file

> **file**: `object`

The file content to be sent, including the URL and name.

### file.name

> **name**: `string`

The name of the file.

### file.url

> **url**: `string`

The URL of the file to be sent.

### from

> **from**: `string`

The sender's identifier.

### message\_type

> **message\_type**: `"file"`

The type of the message, which is 'file' for a file message.

### to

> **to**: `string`

The recipient's identifier.

### viber\_service

> **viber\_service**: [`ViberService`](Vonage%20Messages.Type.ViberService.md)

The Viber service configuration.

## Source

[messages/lib/types/Requests/ViberFileRequest.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/types/Requests/ViberFileRequest.ts#L13)
