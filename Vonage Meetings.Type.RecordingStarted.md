[**Vonage Meetings**](Vonage%20Meetings/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Meetings](Vonage%20Meetings/README.md) / RecordingStarted

# Type alias: RecordingStarted

> **RecordingStarted**: `object`

Represents an event for recording started.

## Remarks

The SDK does not have any functionality for process incoming webhook events.
The types are provided here to help with code completion and TS Compiling

## Type declaration

### event

> **event**: [`RECORDING_STARTED`](Vonage%20Meetings.Enumeration.EventType.md#recording_started)

The type of event, which is 'recording:started'.

### recording\_id

> **recording\_id**: `string`

The unique identifier for the recording.

### session\_id

> **session\_id**: `string`

The unique identifier for the session associated with the recording.

## Source

[meetings/lib/types/events/recordingStartedEvent.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/meetings/lib/types/events/recordingStartedEvent.ts#L10)
