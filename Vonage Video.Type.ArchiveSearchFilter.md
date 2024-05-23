[**Vonage Video**](Vonage%20Video/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Video](Vonage%20Video/README.md) / ArchiveSearchFilter

# Type alias: ArchiveSearchFilter

> **ArchiveSearchFilter**: `object`

Interface representing filters for searching archives.

## Type declaration

### count?

> `optional` **count**: `number`

The number of archives to retrieve starting at the offset. Default is 50, with a maximum of 1000.

### offset?

> `optional` **offset**: `number`

The start offset in the list of existing archives.

### sessionId?

> `optional` **sessionId**: `string`

Retrieve archives for a specific session ID.

## Source

[video/lib/types/ArchiveSearchFilter.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/video/lib/types/ArchiveSearchFilter.ts#L4)
