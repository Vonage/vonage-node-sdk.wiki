[**Vonage Audit**](Vonage%20Audit/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Audit](Vonage%20Audit/README.md) / AuditEvent

# Type alias: AuditEvent

> **AuditEvent**: `object`

Represents an Audit Event.

## Type declaration

### accountId

> **accountId**: `string`

The API_KEY of the Vonage API account that the audit event is associated with.

### context?

> `optional` **context**: `unknown`

Additional context information for the audit event.

### createdAt

> **createdAt**: `string`

The date when the audit event was created.

### eventType

> **eventType**: [`AuditEventTypes`](Vonage%20Audit.Enumeration.AuditEventTypes.md) \| `string`

The type of the audit event.

### id

> **id**: `string`

UUID of the audit event.

### source

> **source**: `"CD"` \| `"DEVAPI"`

The source of the event.

### sourceCountry

> **sourceCountry**: `string`

ISO 3166-1 Alpha-2 country code recorded for the event.

### sourceDescription

> **sourceDescription**: `"Customer Dashboard"` \| `"Developer API"`

Description of the audit event source.

### userEmail?

> `optional` **userEmail**: `string`

Email of the user whose account the audit event is associated with.

### userId?

> `optional` **userId**: `string`

The ID of the user that the audit event is associated with.

## Source

[audit/lib/types/auditEvent.ts:5](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/audit/lib/types/auditEvent.ts#L5)
