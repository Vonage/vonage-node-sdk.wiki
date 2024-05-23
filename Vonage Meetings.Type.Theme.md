[**Vonage Meetings**](Vonage%20Meetings/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Meetings](Vonage%20Meetings/README.md) / Theme

# Type alias: Theme

> **Theme**: `object`

Represents a theme configuration for meeting rooms.

## Type declaration

### accountId?

> `optional` **accountId**: `string`

The application's account ID (ApiKey).

### applicationId?

> `optional` **applicationId**: `string`

The application ID.

### brandImageColored?

> `optional` **brandImageColored**: `string`

Colored logo's key in the storage system.

### brandImageColoredUrl?

> `optional` **brandImageColoredUrl**: `string`

Colored logo's link.

### brandImageWhite?

> `optional` **brandImageWhite**: `string`

White logo's key in the storage system.

### brandImageWhiteUrl?

> `optional` **brandImageWhiteUrl**: `string`

White logo's link.

### brandText

> **brandText**: `string`

The text that will appear on the meeting homepage, in the case that there is no brand image.

### brandedFavicon?

> `optional` **brandedFavicon**: `string`

Favicon key in the storage system.

### brandedFaviconUrl?

> `optional` **brandedFaviconUrl**: `string`

Favicon link.

### domain?

> `optional` **domain**: [`ThemeDomain`](Vonage%20Meetings.Enumeration.ThemeDomain.md)

The domain of the theme, which must be one of 'VCP' or 'VBC'.

### mainColor

> **mainColor**: `string`

The main color that will be used for the meeting room.

### shortCompanyUrl?

> `optional` **shortCompanyUrl**: `string`

The URL that will represent every meeting room with this theme. The value must be unique across Vonage.

### themeId?

> `optional` **themeId**: `string`

The unique identifier for the theme.

### themeName?

> `optional` **themeName**: `string`

The name of the theme (must be unique). If null, a UUID will automatically be generated.

## Source

[meetings/lib/types/theme.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/meetings/lib/types/theme.ts#L6)
