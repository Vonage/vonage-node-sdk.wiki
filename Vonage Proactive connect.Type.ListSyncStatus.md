[**Vonage Proactive connect**](Vonage%20Proactive%20connect/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Proactive connect](Vonage%20Proactive%20connect/README.md) / ListSyncStatus

# Type alias: ListSyncStatus

> **ListSyncStatus**: `object`

Represents the synchronization status of a list.

## Type declaration

### dataModified

> **dataModified**: `boolean`

Indicates whether one or more list items were added, removed, and/or modified since the latest sync.

### details?

> `optional` **details**: `string`

Additional details on the synchronization status (optional).

### dirty

> **dirty**: `boolean`

Indicates whether the list content or metadata were modified since the last sync.

### metadataModified

> **metadataModified**: `boolean`

Indicates whether the list metadata (definition) is modified since the latest sync.

### value

> **value**: [`SyncStatus`](Vonage%20Proactive%20connect.Enumeration.SyncStatus.md)

The synchronization status value, which should be one of the values from the 'SyncStatus' enum.

## Source

[proactive-connect/lib/types/listSyncStatus.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/proactive-connect/lib/types/listSyncStatus.ts#L6)
