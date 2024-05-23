[**Vonage Meetings**](Vonage%20Meetings/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Meetings](Vonage%20Meetings/README.md) / RecordingReady

# Type alias: RecordingReady

> **RecordingReady**: `object`

Represents an event type for recording readiness.

## Remarks

The SDK does not have any functionality for process incoming webhook events.
The types are provided here to help with code completion and TS Compiling

## Type declaration

### duration

> **duration**: `number`

The duration of the recording in seconds.

### ended\_at

> **ended\_at**: `string`

The date and time when the recording ended.

### event

> **event**: [`RECORDING_READY`](Vonage%20Meetings.Enumeration.EventType.md#recording_ready)

The type of event, which is 'recording:ready'.

### recording\_id

> **recording\_id**: `string`

The unique identifier for the recording.

### room\_id

> **room\_id**: `string`

The unique identifier for the room associated with the recording.

### session\_id

> **session\_id**: `string`

The unique identifier for the session associated with the recording.

### started\_at

> **started\_at**: `string`

The date and time when the recording started.

### url

> **url**: `string`

The URL where the recording can be accessed.

## Source

[meetings/lib/types/events/recordingReadyEvent.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/meetings/lib/types/events/recordingReadyEvent.ts#L10)
