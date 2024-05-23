[**Vonage Video**](Vonage%20Video/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Video](Vonage%20Video/README.md) / ArchiveLayout

# Type alias: ArchiveLayout

> **ArchiveLayout**: `object`

Represents the layout configuration for an archive.

## Type declaration

### screenshareType?

> `optional` **screenshareType**: `string`

Optional: The screenshare layout type to use when there is a screen-sharing
stream in the archive (only applicable if type is 'bestFit' and
screenshareType is set).

### stylesheet?

> `optional` **stylesheet**: `string`

Optional: The stylesheet used for custom layout (only applicable if type is 'custom').

### type

> **type**: [`LayoutType`](Vonage%20Video.Enumeration.LayoutType.md)

The type of layout to be used for the archive.

## Source

[video/lib/types/ArchiveLayout.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/video/lib/types/ArchiveLayout.ts#L6)
