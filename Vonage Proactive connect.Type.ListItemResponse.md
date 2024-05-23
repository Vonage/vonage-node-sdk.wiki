[**Vonage Proactive connect**](Vonage%20Proactive%20connect/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Proactive connect](Vonage%20Proactive%20connect/README.md) / ListItemResponse

# Type alias: ListItemResponse\<DataType\>

> **ListItemResponse**\<`DataType`\>: `Omit`\<[`ListItem`](Vonage%20Proactive%20connect.Type.ListItem.md)\<`DataType`\>, `"createdAt"` \| `"updatedAt"` \| `"listId"`\> & `object` & [`APILinks`](Vonage%20Server%20Client.Type.APILinks.md)

Represents a response object for a list item with associated data.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

## Type declaration

### created\_at

> **created\_at**: `string`

The creation date and time of the list item.

### list\_id

> **list\_id**: `string`

The unique identifier of the list to which this item belongs.

### updated\_at

> **updated\_at**: `string`

The last update date and time of the list item.

## Type parameters

• **DataType**

The type of data associated with the list item.

## Source

[proactive-connect/lib/types/responses/listItemResponse.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/proactive-connect/lib/types/responses/listItemResponse.ts#L11)
