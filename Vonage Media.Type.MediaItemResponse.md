[**Vonage Media**](Vonage%20Media/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Media](Vonage%20Media/README.md) / MediaItemResponse

# Type alias: MediaItemResponse

> **MediaItemResponse**: `object`

Represents the response data for a media item.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

## Type declaration

### accountId

> **accountId**: `string`

The ID of your Nexmo account. This is the same as your API key.

### etag

> **etag**: `string`

An identifier for the content. This will change if the content of the file has been changed
(i.e., if you upload a new version of the file). For more information, see Wikipedia: HTTP ETag.

### id

> **id**: `string`

A UUID representing the object.

### maxDownloadsAllowed

> **maxDownloadsAllowed**: `number`

The maximum number of times the file may be downloaded.

### mediaSize

> **mediaSize**: `number`

The size of the file in bytes.

### metadataPrimary

> **metadataPrimary**: `string`

A user-set string containing metadata about the media file.

### metadataSecondary

> **metadataSecondary**: `string`

A user-set string containing further metadata about the media file.

### mimeType

> **mimeType**: `string`

The IETF MIME type of the file.

### originalFileName

> **originalFileName**: `string`

The filename of the object as it was originally uploaded.

### public

> **public**: `boolean`

Whether the item is available for download without authentication.

### storeId

> **storeId**: `string`

An internal identifier of how the file is stored.

### timeCreated

> **timeCreated**: `string`

A timestamp for the time that the file was created.

### timeLastUpdated

> **timeLastUpdated**: `string`

A timestamp for the time that the file was last modified.

### timesDownloaded

> **timesDownloaded**: `number`

The number of times the file has been downloaded.

## Source

[lib/types/Responses/mediaItemResponse.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/media/lib/types/Responses/mediaItemResponse.ts#L8)
