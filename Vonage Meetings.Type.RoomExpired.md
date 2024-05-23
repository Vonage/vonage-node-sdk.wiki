[**Vonage Meetings**](Vonage%20Meetings/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Meetings](Vonage%20Meetings/README.md) / RoomExpired

# Type alias: RoomExpired

> **RoomExpired**: `object`

Represents an event for a room expiration.

## Remarks

The SDK does not have any functionality for process incoming webhook events.
The types are provided here to help with code completion and TS Compiling

## Type declaration

### created\_at

> **created\_at**: `string`

The date and time when the room was created, expressed in ISO 8601 format.

### event

> **event**: [`ROOM_EXPIRED`](Vonage%20Meetings.Enumeration.EventType.md#room_expired)

The type of event, which is 'room:expired'.

### expires\_at

> **expires\_at**: `string`

The date and time when the room will expire, expressed in ISO 8601 format.
The value must be greater than 10 minutes from now.

### room\_id

> **room\_id**: `string`

The unique identifier for the room.

### room\_type

> **room\_type**: [`MeetingType`](Vonage%20Meetings.Enumeration.MeetingType.md)

The type of meeting associated with the room.

## Source

[meetings/lib/types/events/roomExpiredEvent.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/meetings/lib/types/events/roomExpiredEvent.ts#L10)
