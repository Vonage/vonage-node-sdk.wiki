[**Vonage Proactive connect**](Vonage%20Proactive%20connect/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Proactive connect](Vonage%20Proactive%20connect/README.md) / ListPageResponse

# Type alias: ListPageResponse

> **ListPageResponse**: `object` & [`APILinks`](Vonage%20Server%20Client.Type.APILinks.md)

Represents a paginated response containing a list of lists with associated metadata.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

## Type declaration

### \_embedded

> **\_embedded**: `object`

An embedded object containing an array of list responses with associated metadata.

### \_embedded.lists

> **lists**: [`ListResponse`](Vonage%20Proactive%20connect.Type.ListResponse.md)[]

An array of list responses with associated metadata.

### order

> **order**: [`SortOrder`](Vonage%20Proactive%20connect.Enumeration.SortOrder.md)

The sorting order applied to the lists.

### page

> **page**: `number`

The page number of the current page.

### page\_size

> **page\_size**: `number`

The number of lists per page.

### total\_items

> **total\_items**: `number`

The total number of lists across all pages.

### total\_pages

> **total\_pages**: `number`

The total number of pages.

## Source

[proactive-connect/lib/types/responses/listPageResponse.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/proactive-connect/lib/types/responses/listPageResponse.ts#L11)
