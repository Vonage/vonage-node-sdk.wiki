[**Vonage Audit**](Vonage%20Audit/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Audit](Vonage%20Audit/README.md) / AuditEventListResponse

# Type alias: AuditEventListResponse

> **AuditEventListResponse**: `object`

Represents the response containing a list of audit events.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`

## Type declaration

### \_embedded?

> `optional` **\_embedded**: `object`

An object containing an array of audit events.

### \_embedded.events

> **events**: [`AuditEvent`](Vonage%20Audit.Type.AuditEvent.md)[]

### \_links

> **\_links**: [`APILinks`](Vonage%20Server%20Client.Type.APILinks.md)

Links associated with the API response.

### page

> **page**: [`AuditEventPage`](Vonage%20Audit.Type.AuditEventPage.md)

Information about the pagination and page details.

## Source

[audit/lib/types/auditEventListResponse.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/audit/lib/types/auditEventListResponse.ts#L12)
