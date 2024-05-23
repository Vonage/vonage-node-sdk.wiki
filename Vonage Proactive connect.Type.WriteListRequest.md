[**Vonage Proactive connect**](Vonage%20Proactive%20connect/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Proactive connect](Vonage%20Proactive%20connect/README.md) / WriteListRequest

# Type alias: WriteListRequest

> **WriteListRequest**: `Pick`\<[`List`](Vonage%20Proactive%20connect.Type.List.md), `"name"` \| `"description"` \| `"tags"` \| `"attributes"`\> & `object`

Represents a request object for creating or updating a list with associated metadata.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

## Type declaration

### datasource?

> `optional` **datasource**: [`ListManualDatasource`](Vonage%20Proactive%20connect.Type.ListManualDatasource.md) \| [`SaleForceDataSourceRequest`](Vonage%20Proactive%20connect.Type.SaleForceDataSourceRequest.md)

The data source for the list, which can be either a manual data source or a Salesforce data source.

## Source

[proactive-connect/lib/types/requests/writeListRequest.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/proactive-connect/lib/types/requests/writeListRequest.ts#L27)
