[**Vonage Meetings**](Vonage%20Meetings/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Meetings](Vonage%20Meetings/README.md) / RoomExpiredInterface

# Interface: ~~RoomExpiredInterface~~

## Deprecated

Exported as interface in error. Please use RoomExpired

## Extends

- [`RoomExpired`](Vonage%20Meetings.Type.RoomExpired.md)

## Properties

### ~~created\_at~~

> **created\_at**: `string`

The date and time when the room was created, expressed in ISO 8601 format.

#### Inherited from

`RoomExpired.created_at`

#### Source

[meetings/lib/types/events/roomExpiredEvent.ts:35](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/meetings/lib/types/events/roomExpiredEvent.ts#L35)

***

### ~~event~~

> **event**: [`ROOM_EXPIRED`](Vonage%20Meetings.Enumeration.EventType.md#room_expired)

The type of event, which is 'room:expired'.

#### Inherited from

`RoomExpired.event`

#### Source

[meetings/lib/types/events/roomExpiredEvent.ts:14](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/meetings/lib/types/events/roomExpiredEvent.ts#L14)

***

### ~~expires\_at~~

> **expires\_at**: `string`

The date and time when the room will expire, expressed in ISO 8601 format.
The value must be greater than 10 minutes from now.

#### Inherited from

`RoomExpired.expires_at`

#### Source

[meetings/lib/types/events/roomExpiredEvent.ts:30](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/meetings/lib/types/events/roomExpiredEvent.ts#L30)

***

### ~~room\_id~~

> **room\_id**: `string`

The unique identifier for the room.

#### Inherited from

`RoomExpired.room_id`

#### Source

[meetings/lib/types/events/roomExpiredEvent.ts:19](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/meetings/lib/types/events/roomExpiredEvent.ts#L19)

***

### ~~room\_type~~

> **room\_type**: [`MeetingType`](Vonage%20Meetings.Enumeration.MeetingType.md)

The type of meeting associated with the room.

#### Inherited from

`RoomExpired.room_type`

#### Source

[meetings/lib/types/events/roomExpiredEvent.ts:24](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/meetings/lib/types/events/roomExpiredEvent.ts#L24)
