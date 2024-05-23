[**Vonage Messages**](Vonage%20Messages/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Messages](Vonage%20Messages/README.md) / MessengerFileRequest

# Type alias: MessengerFileRequest

> **MessengerFileRequest**: `object`

Represents a request to send a file message via the Messenger channel.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure request structure before it's transformed into `snake_case` for the API call.

## Type declaration

### channel

> **channel**: `"messenger"`

The channel for sending the message, which is set to 'messenger'.

### client\_ref

> **client\_ref**: `string`

A client reference string for tracking the message.

### file

> **file**: `object`

The file content of the message, including the URL of the file.

### file.url

> **url**: `string`

The URL of the file.

### from

> **from**: `string`

The sender of the message.

### message\_type

> **message\_type**: `"file"`

The message type, which is set to 'file' for a file message.

### messenger

> **messenger**: [`MessengerType`](Vonage%20Messages.Type.MessengerType.md)

Additional details about the Messenger message type.

### to

> **to**: `string`

The recipient of the message.

## Source

[messages/lib/types/Requests/MessengerFileRequest.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/types/Requests/MessengerFileRequest.ts#L13)
