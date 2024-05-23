[**Vonage Proactive connect**](Vonage%20Proactive%20connect/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Proactive connect](Vonage%20Proactive%20connect/README.md) / ListSalesForceDataSource

# Type alias: ListSalesForceDataSource

> **ListSalesForceDataSource**: `object`

Represents a Salesforce data source for a list.

## Type declaration

### integrationId

> **integrationId**: `string`

The integration ID defining Salesforce credentials to use for this data source.

### soql

> **soql**: `string`

The SOQL query defining which data to fetch from Salesforce.

### type

> **type**: `"salesforce"`

The type of the data source, which is always 'salesforce'.

## Source

[proactive-connect/lib/types/listSalesForceDataSource.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/proactive-connect/lib/types/listSalesForceDataSource.ts#L4)
