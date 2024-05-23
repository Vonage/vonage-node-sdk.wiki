[**Vonage Audit**](Vonage%20Audit/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Audit](Vonage%20Audit/README.md) / AuditEventResponse

# Type alias: AuditEventResponse

> **AuditEventResponse**: `object` & `Pick`\<[`AuditEvent`](Vonage%20Audit.Type.AuditEvent.md), `"id"` \| `"source"` \| `"context"`\>

Represents an Audit Event.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`

## Type declaration

### account\_id

> **account\_id**: `string`

The API_KEY of the Vonage API account that the audit event is associated with.

### created\_at

> **created\_at**: `string`

The date when the audit event was created.

### event\_type

> **event\_type**: [`AuditEventTypes`](Vonage%20Audit.Enumeration.AuditEventTypes.md) \| `string`

The type of the audit event.

### source\_country

> **source\_country**: `string`

ISO 3166-1 Alpha-2 country code recorded for the event.

### source\_description

> **source\_description**: `Pick`\<[`AuditEvent`](Vonage%20Audit.Type.AuditEvent.md), `"sourceDescription"`\>

Description of the audit event source.

### user\_email?

> `optional` **user\_email**: `string`

Email of the user whose account the audit event is associated with.

### user\_id?

> `optional` **user\_id**: `string`

The ID of the user that the audit event is associated with.

## Source

[audit/lib/types/auditEventResponse.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/audit/lib/types/auditEventResponse.ts#L11)
