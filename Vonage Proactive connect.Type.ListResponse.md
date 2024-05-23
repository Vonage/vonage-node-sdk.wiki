[**Vonage Proactive connect**](Vonage%20Proactive%20connect/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Proactive connect](Vonage%20Proactive%20connect/README.md) / ListResponse

# Type alias: ListResponse

> **ListResponse**: `Omit`\<[`List`](Vonage%20Proactive%20connect.Type.List.md), `"createdAt"` \| `"updatedAt"` \| `"itemsCount"`\> & `object` & [`APILinks`](Vonage%20Server%20Client.Type.APILinks.md)

Represents a response object for a list with associated metadata and synchronization details.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

## Type declaration

### created\_at

> **created\_at**: `string`

The creation date and time of the list.

### datasource?

> `optional` **datasource**: [`ListManualDatasource`](Vonage%20Proactive%20connect.Type.ListManualDatasource.md) \| [`SaleForceDataSourceResponse`](Vonage%20Proactive%20connect.Type.SaleForceDataSourceResponse.md)

The data source for the list, which can be either a manual data source or a Salesforce data source.

### items\_count

> **items\_count**: `number`

The number of items in the list.

### sync\_status

> **sync\_status**: [`SyncStatusResponse`](Vonage%20Proactive%20connect.Type.SyncStatusResponse.md)

The synchronization status of the list.

### updated\_at

> **updated\_at**: `string`

The last update date and time of the list.

## Source

[proactive-connect/lib/types/responses/listResponse.ts:50](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/proactive-connect/lib/types/responses/listResponse.ts#L50)
