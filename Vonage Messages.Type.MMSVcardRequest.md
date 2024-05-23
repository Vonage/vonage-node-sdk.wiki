[**Vonage Messages**](Vonage%20Messages/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Messages](Vonage%20Messages/README.md) / MMSVcardRequest

# Type alias: MMSVcardRequest

> **MMSVcardRequest**: `object`

Represents a request for sending a vCard message via the MMS (Multimedia Messaging Service) channel.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

## Type declaration

### channel

> **channel**: `"mms"`

The channel through which the message will be sent, which is 'mms' for MMS.

### client\_ref

> **client\_ref**: `string`

A client-defined reference string for the message.

### from

> **from**: `string`

The sender's phone number or identifier.

### message\_type

> **message\_type**: `"vcard"`

The type of the message, which is 'vcard' for a vCard message.

### to

> **to**: `string`

The recipient's phone number or identifier.

### vcard

> **vcard**: `object`

The vCard content of the message, including the URL of the vCard file.

### vcard.url

> **url**: `string`

The URL of the vCard file to be sent in the message.

## Source

[messages/lib/types/Requests/MMSVcardRequest.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/messages/lib/types/Requests/MMSVcardRequest.ts#L11)
