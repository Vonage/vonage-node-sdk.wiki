[**Vonage Media**](Vonage%20Media/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Media](Vonage%20Media/README.md) / MediaItemPageResponse

# Type alias: MediaItemPageResponse

> **MediaItemPageResponse**: `object`

Represents the response data for a page of media items.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

## Type declaration

### \_embedded

> **\_embedded**: `object`

A collection of media items.

### \_embedded.media

> **media**: [`MediaItemResponse`](Vonage%20Media.Type.MediaItemResponse.md)[]

### \_links

> **\_links**: `object` & `APILinks`

Links to navigate through pages.

#### Type declaration

##### first?

> `optional` **first**: `APILink`

Link to the first page.

##### last?

> `optional` **last**: `APILink`

Link to the last page.

##### next?

> `optional` **next**: `APILink`

Link to the next page.

##### prev?

> `optional` **prev**: `APILink`

Link to the previous page.

##### start?

> `optional` **start**: `APILink`

Link to the start page.

### count

> **count**: `number`

The total number of records returned by your request.

### page\_index

> **page\_index**: `number`

The page_index used in your request.

### page\_size

> **page\_size**: `number`

The amount of records returned in this response.

## Source

[lib/types/Responses/mediaItemResponsePage.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/media/lib/types/Responses/mediaItemResponsePage.ts#L11)
