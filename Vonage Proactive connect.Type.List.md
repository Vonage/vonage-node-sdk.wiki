[**Vonage Proactive connect**](Vonage%20Proactive%20connect/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Proactive connect](Vonage%20Proactive%20connect/README.md) / List

# Type alias: List

> **List**: `object`

Represents a list with associated metadata and synchronization details.

## Type declaration

### attributes?

> `optional` **attributes**: [`ListAttribute`](Vonage%20Proactive%20connect.Type.ListAttribute.md)[]

An array of attributes associated with the list (optional).

### createdAt

> **createdAt**: `string`

The creation date and time of the list.

### datasource?

> `optional` **datasource**: [`ListSalesForceDataSource`](Vonage%20Proactive%20connect.Type.ListSalesForceDataSource.md) \| [`ListManualDatasource`](Vonage%20Proactive%20connect.Type.ListManualDatasource.md)

The data source for the list, which can be either a Salesforce data source
or a manual data source.

### description?

> `optional` **description**: `string`

The description of the list (optional).

### id

> **id**: `string`

The unique identifier for the list.

### itemsCount

> **itemsCount**: `number`

The number of items in the list.

### name

> **name**: `string`

The name of the list.

### syncStatus

> **syncStatus**: [`ListSyncStatus`](Vonage%20Proactive%20connect.Type.ListSyncStatus.md)

The synchronization status of the list.

### tags?

> `optional` **tags**: `string`[]

An array of tags associated with the list (optional).

### updatedAt

> **updatedAt**: `string`

The last update date and time of the list.

## Source

[proactive-connect/lib/types/list.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/proactive-connect/lib/types/list.ts#L9)
