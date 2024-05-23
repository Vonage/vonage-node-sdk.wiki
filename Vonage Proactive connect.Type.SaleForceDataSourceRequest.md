[**Vonage Proactive connect**](Vonage%20Proactive%20connect/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Proactive connect](Vonage%20Proactive%20connect/README.md) / SaleForceDataSourceRequest

# Type alias: SaleForceDataSourceRequest

> **SaleForceDataSourceRequest**: `Omit`\<[`ListSalesForceDataSource`](Vonage%20Proactive%20connect.Type.ListSalesForceDataSource.md), `"integrationId"`\> & `object`

Represents a response object for a Salesforce data source with modified integration ID.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

## Type declaration

### integration\_id

> **integration\_id**: `string`

The integration ID defining Salesforce credentials to use for this data source.

## Source

[proactive-connect/lib/types/requests/writeListRequest.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/proactive-connect/lib/types/requests/writeListRequest.ts#L11)
