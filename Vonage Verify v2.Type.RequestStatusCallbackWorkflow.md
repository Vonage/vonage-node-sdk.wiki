[**Vonage Verify v2**](Vonage%20Verify%20v2/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Verify v2](Vonage%20Verify%20v2/README.md) / RequestStatusCallbackWorkflow

# Type alias: RequestStatusCallbackWorkflow

> **RequestStatusCallbackWorkflow**: `object`

Represents a workflow step within a verification request's status callback.

## Type declaration

### channel

> **channel**: [`Channels`](Vonage%20Verify%20v2.Enumeration.Channels.md)

The communication channel associated with this workflow step.

### initiated\_at

> **initiated\_at**: `string`

The date and time when this workflow step was initiated in ISO 8601 format.

### status

> **status**: [`RequestWorkflowStatus`](Vonage%20Verify%20v2.Enumeration.RequestWorkflowStatus.md)

The status of this workflow step within the verification request.

## Source

[verify2/lib/types/requestStatusCallbackWorkflow.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify2/lib/types/requestStatusCallbackWorkflow.ts#L6)
