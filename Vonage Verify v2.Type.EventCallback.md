[**Vonage Verify v2**](Vonage%20Verify%20v2/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Verify v2](Vonage%20Verify%20v2/README.md) / EventCallback

# Type alias: EventCallback

> **EventCallback**: `object`

Represents an event callback received for a verification request.

## Type declaration

### channel

> **channel**: [`Channels`](Vonage%20Verify%20v2.Enumeration.Channels.md)

The communication channel for the verification request.

### client\_ref?

> `optional` **client\_ref**: `string`

(Optional) The client reference given in the original Verify request.

### finalized\_at

> **finalized\_at**: `string`

The date and time when the verification request was completed
in ISO 8601 format.

### request\_id

> **request\_id**: `string`

The ID of the verification request associated with the event.

### status

> **status**: [`EventStatus`](Vonage%20Verify%20v2.Enumeration.EventStatus.md)

The status of the event.

### triggerd\_at

> **triggerd\_at**: `string`

The date and time when the event was triggered in ISO 8601 format.

### type

> **type**: `string`

The type of response for the event.

## Source

[verify2/lib/types/eventCallback.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify2/lib/types/eventCallback.ts#L6)
