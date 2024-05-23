[**Vonage Proactive connect**](Vonage%20Proactive%20connect/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Proactive connect](Vonage%20Proactive%20connect/README.md) / Event

# Type alias: Event

> **Event**: `object`

Represents an event that captures various activities or changes in the
system, such as changes to user subscribe status, the creation of a new
list based on a response, the invocation of a chat bot agent, or the
triggering of certain analytics.

## Type declaration

### data

> **data**: `unknown`

The data associated with the event (unknown type).

### id

> **id**: `string`

The unique identifier for the event.

### jobId

> **jobId**: `string`

The unique identifier for the job related to the event.

### occurredAt

> **occurredAt**: `string`

The date and time when the event occurred.

### recipientId

> **recipientId**: `string`

The string identifier of a recipient, such as an email or phone number.

### runId

> **runId**: `string`

The unique identifier for the run related to the event.

### srcCtx

> **srcCtx**: `string`

The name of the segment or matcher related to the event.

### type

> **type**: [`EventTypes`](Vonage%20Proactive%20connect.Enumeration.EventTypes.md)

The type of the event, which should be one of the values from the 'EventTypes' enum.

## Source

[proactive-connect/lib/types/event.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/proactive-connect/lib/types/event.ts#L9)
