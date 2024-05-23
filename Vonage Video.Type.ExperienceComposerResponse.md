[**Vonage Video**](Vonage%20Video/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Video](Vonage%20Video/README.md) / ExperienceComposerResponse

# Type alias: ExperienceComposerResponse

> **ExperienceComposerResponse**: `object`

Represents a response from the Experience Composer.

## Type declaration

### applicationId

> **applicationId**: `string`

The application ID associated with the response.

### createdAt

> **createdAt**: `number`

The timestamp when the response was created (milliseconds since the Unix epoch).

### id

> **id**: `string`

The unique ID of the response.

### reason?

> `optional` **reason**: `string`

An optional reason for the status, if available.

### resolution

> **resolution**: [`ExperienceComposerResolution`](Vonage%20Video.Enumeration.ExperienceComposerResolution.md)

The resolution used by the Experience Composer.

### sessionId

> **sessionId**: `string`

The session ID associated with the response.

### status

> **status**: `"starting"` \| `"started"` \| `"stopped"` \| `"failed"`

The status of the response, which can be one of: "starting", "started", "stopped", "failed".

### streamId

> **streamId**: `string`

The stream ID associated with the response.

### updatedAt

> **updatedAt**: `number`

The timestamp when the response was last updated (milliseconds since the Unix epoch).

### url

> **url**: `string`

The URL associated with the response.

## Source

[video/lib/types/Response/ExperienceComposerResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/video/lib/types/Response/ExperienceComposerResponse.ts#L6)
