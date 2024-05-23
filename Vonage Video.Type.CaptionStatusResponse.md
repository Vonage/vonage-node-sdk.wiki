[**Vonage Video**](Vonage%20Video/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Video](Vonage%20Video/README.md) / CaptionStatusResponse

# Type alias: CaptionStatusResponse

> **CaptionStatusResponse**: `object`

Represents a response containing the status of captions for a live streaming broadcast.

## Type declaration

### applicationId

> **applicationId**: `string`

The Vonage Application UUID.

### captionId

> **captionId**: `string`

The unique ID for the caption.

### createdAt

> **createdAt**: `number`

The time when the caption was created, expressed in milliseconds since the
Unix epoch (January 1, 1970, 00:00:00 UTC).

### duration

> **duration**: `number`

The duration of the caption, in seconds.

### languageCode

> **languageCode**: `"en-us"`

The language code of the captions (e.g., "en-us" for English, US).

### provider

> **provider**: `"aws-transcribe"`

The caption provider (e.g., "aws-transcribe").

### reason?

> `optional` **reason**: `string`

An optional reason for the caption status.

### sessionId

> **sessionId**: `string`

The Vonage Video session ID associated with the broadcast.

### status

> **status**: [`CaptionStatus`](Vonage%20Video.Enumeration.CaptionStatus.md)

The status of the captions.

### updatedAt

> **updatedAt**: `number`

The timestamp when the caption was last updated, expressed in milliseconds since the Unix epoch.

## Source

[video/lib/types/Response/CaptionStatusResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/video/lib/types/Response/CaptionStatusResponse.ts#L6)
