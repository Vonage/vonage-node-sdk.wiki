[**Vonage Audit**](Vonage%20Audit/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Audit](Vonage%20Audit/README.md) / AuditParams

# Type alias: AuditParams

> **AuditParams**: `object`

Represents parameters for querying audit events.

## Type declaration

### dateFrom?

> `optional` **dateFrom**: `string`

The start date for the audit event query.

### dateTo?

> `optional` **dateTo**: `string`

The end date for the audit event query.

### eventType?

> `optional` **eventType**: [`AuditEventTypes`](Vonage%20Audit.Enumeration.AuditEventTypes.md) \| `string`

The type of the audit event to filter by.

### page?

> `optional` **page**: `number`

The page number for paginated results.

### searchText?

> `optional` **searchText**: `string`

Text to search within audit event descriptions.

### size?

> `optional` **size**: `number`

The number of items per page.

## Source

[audit/lib/types/auditParams.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/audit/lib/types/auditParams.ts#L6)
