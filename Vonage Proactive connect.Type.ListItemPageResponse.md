[**Vonage Proactive connect**](Vonage%20Proactive%20connect/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Proactive connect](Vonage%20Proactive%20connect/README.md) / ListItemPageResponse

# Type alias: ListItemPageResponse\<DataType\>

> **ListItemPageResponse**\<`DataType`\>: `object` & [`APILinks`](Vonage%20Server%20Client.Type.APILinks.md)

Represents a paginated response containing a list of items with associated metadata.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

## Type declaration

### \_embedded

> **\_embedded**: `object`

An embedded object containing an array of list items and their associated data.

### \_embedded.items

> **items**: [`ListItemResponse`](Vonage%20Proactive%20connect.Type.ListItemResponse.md)\<`DataType`\>[]

An array of list item responses with associated data.

### order

> **order**: [`SortOrder`](Vonage%20Proactive%20connect.Enumeration.SortOrder.md)

The sorting order applied to the list items.

### page

> **page**: `number`

The page number of the current page.

### page\_size

> **page\_size**: `number`

The number of items per page.

### total\_items

> **total\_items**: `number`

The total number of items across all pages.

### total\_pages

> **total\_pages**: `number`

The total number of pages.

## Type parameters

• **DataType**

The type of data associated with the list items.

## Source

[proactive-connect/lib/types/responses/listItemPageResponse.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/proactive-connect/lib/types/responses/listItemPageResponse.ts#L12)
