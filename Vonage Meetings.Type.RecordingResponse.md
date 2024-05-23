[**Vonage Meetings**](Vonage%20Meetings/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Meetings](Vonage%20Meetings/README.md) / RecordingResponse

# Type alias: RecordingResponse

> **RecordingResponse**: `object`

Represents a response for a recording.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`

## Type declaration

### \_links

> **\_links**: `object`

Links for accessing the recording URL.

### \_links.url

> **url**: [`APILink`](Vonage%20Server%20Client.Type.APILink.md)

The URL to access the recording.

### ended\_at

> **ended\_at**: `string`

The date when the recording ended, expressed in ISO 8601 format.

### id

> **id**: `string`

The ID of the recording.

### session\_id

> **session\_id**: `string`

The session ID corresponding to the recording.

### started\_at

> **started\_at**: `string`

The date when the recording started, expressed in ISO 8601 format.

### status

> **status**: [`RecordingStatus`](Vonage%20Meetings.Enumeration.RecordingStatus.md)

The current status of the recording.

## Source

[meetings/lib/types/response/recordingResponse.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/meetings/lib/types/response/recordingResponse.ts#L11)
