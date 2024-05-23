[**Vonage Proactive connect**](Vonage%20Proactive%20connect/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Proactive connect](Vonage%20Proactive%20connect/README.md) / FindListItemParams

# Type alias: FindListItemParams

> **FindListItemParams**: `object`

Represents parameters for finding list items.

## Type declaration

### order?

> `optional` **order**: [`SortOrder`](Vonage%20Proactive%20connect.Enumeration.SortOrder.md)

The sorting order for the list items.
Should be one of the values from the 'SortOrder' enum (ASC or DESC).

### page?

> `optional` **page**: `number`

The page number for pagination.

### pageSize?

> `optional` **pageSize**: `number`

The number of items per page for pagination.

## Source

[proactive-connect/lib/types/findListItemParams.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/proactive-connect/lib/types/findListItemParams.ts#L6)
