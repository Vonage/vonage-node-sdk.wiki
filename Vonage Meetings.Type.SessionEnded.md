[**Vonage Meetings**](Vonage%20Meetings/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Meetings](Vonage%20Meetings/README.md) / SessionEnded

# Type alias: SessionEnded

> **SessionEnded**: `object`

Represents an event for a session ending.

## Remarks

The SDK does not have any functionality for process incoming webhook events.
The types are provided here to help with code completion and TS Compiling

## Type declaration

### ended\_at

> **ended\_at**: `string`

The date and time when the session ended.

### event

> **event**: [`SESSION_ENDED`](Vonage%20Meetings.Enumeration.EventType.md#session_ended)

The type of event, which is 'session:ended'.

### room\_id

> **room\_id**: `string`

The unique identifier for the room associated with the session.

### session\_id

> **session\_id**: `string`

The unique identifier for the session.

### started\_at

> **started\_at**: `string`

The date and time when the session started.

## Source

[meetings/lib/types/events/sessionEndedEvent.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/meetings/lib/types/events/sessionEndedEvent.ts#L10)
