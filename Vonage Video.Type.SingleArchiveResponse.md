[**Vonage Video**](Vonage%20Video/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Video](Vonage%20Video/README.md) / SingleArchiveResponse

# Type alias: SingleArchiveResponse

> **SingleArchiveResponse**: `object`

Represents the details of a single archive.

## Type declaration

### createdAt

> **createdAt**: `number`

The timestamp when the archive was created, expressed in milliseconds since the Unix epoch.

### duration

> **duration**: `number`

The duration of the archive in seconds.

### hasAudio

> **hasAudio**: `boolean`

Indicates whether the archive has audio.

### hasVideo

> **hasVideo**: `boolean`

Indicates whether the archive has video.

### id

> **id**: `string`

The unique identifier of the archive.

### name

> **name**: `string`

The name of the archive.

### outputMode

> **outputMode**: `string`

The output mode of the archive.

### projectId

> **projectId**: `string`

The unique identifier of the project to which the archive belongs.

### reason

> **reason**: `string`

The reason for the archive status.

### resolution

> **resolution**: `string`

The resolution of the archive.

### sessionId

> **sessionId**: `string`

The unique identifier of the session associated with the archive.

### size

> **size**: `number`

The size of the archive in bytes.

### status

> **status**: `string`

The status of the archive.

### streamMode

> **streamMode**: `string`

The stream mode of the archive.

### streams?

> `optional` **streams**: `string`[]

An array of stream identifiers associated with the archive.

### url?

> `optional` **url**: `string`

The URL of the archive.

## Source

[video/lib/types/Response/SingleArchiveResponse.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/video/lib/types/Response/SingleArchiveResponse.ts#L4)
