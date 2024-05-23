[**Vonage Meetings**](Vonage%20Meetings/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Meetings](Vonage%20Meetings/README.md) / SessionStarted

# Type alias: SessionStarted

> **SessionStarted**: `object`

Represents an event for a session starting.

## Remarks

The SDK does not have any functionality for process incoming webhook events.
The types are provided here to help with code completion and TS Compiling

## Type declaration

### event

> **event**: [`SESSION_STARTED`](Vonage%20Meetings.Enumeration.EventType.md#session_started)

The type of event, which is 'session:started'.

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

[meetings/lib/types/events/sessionStartedEvent.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/meetings/lib/types/events/sessionStartedEvent.ts#L10)
