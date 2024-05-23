[**Vonage Proactive connect**](Vonage%20Proactive%20connect/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Proactive connect](Vonage%20Proactive%20connect/README.md) / ListItem

# Type alias: ListItem\<DataType\>

> **ListItem**\<`DataType`\>: `object`

Represents an item within a list, with associated metadata and data of a generic type.

## Type parameters

• **DataType**

The type of data associated with the list item.

## Type declaration

### createdAt?

> `optional` **createdAt**: `string`

The creation date and time of the list item (optional).

### data

> **data**: `DataType`

The data associated with the list item.

### id

> **id**: `string`

The unique identifier for the list item.

### listId

> **listId**: `string`

The unique identifier of the list to which this item belongs.

### updatedAt?

> `optional` **updatedAt**: `string`

The last update date and time of the list item (optional).

## Source

[proactive-connect/lib/types/listItem.ts:5](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/proactive-connect/lib/types/listItem.ts#L5)
