[**Vonage Proactive connect**](Vonage%20Proactive%20connect/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Proactive connect](Vonage%20Proactive%20connect/README.md) / SyncStatusResponse

# Type alias: SyncStatusResponse

> **SyncStatusResponse**: `Omit`\<[`ListSyncStatus`](Vonage%20Proactive%20connect.Type.ListSyncStatus.md), `"metadataModified"` \| `"dataModified"`\> & `object`

Represents a response object for synchronization status with modified metadata and data flags.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

## Type declaration

### data\_modified

> **data\_modified**: `boolean`

Indicates whether one or more list items were added, removed, and/or modified since the latest sync.

### metadata\_modified

> **metadata\_modified**: `boolean`

Indicates whether the list metadata (definition) is modified since the latest sync.

## Source

[proactive-connect/lib/types/responses/listResponse.ts:13](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/proactive-connect/lib/types/responses/listResponse.ts#L13)
