[**Vonage Verify v2**](Vonage%20Verify%20v2/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Verify v2](Vonage%20Verify%20v2/README.md) / RequestStatusCallback

# Type alias: RequestStatusCallback

> **RequestStatusCallback**: `object`

Represents a callback received for the status update of a
verification request.

## Type declaration

### channel\_timeout

> **channel\_timeout**: `number`

The number of seconds before the current step in the verification
request times out.

### request\_id

> **request\_id**: `string`

The ID of the verification request associated with the callback.

### status

> **status**: [`RequestStatus`](Vonage%20Verify%20v2.Enumeration.RequestStatus.md)

The status of the verification request.

### submitted\_at

> **submitted\_at**: `string`

The date and time when the verification request was submitted
in ISO 8601 format.

### type

> **type**: `string`

The type of response for the callback.

### workflow

> **workflow**: [`RequestStatusCallbackWorkflow`](Vonage%20Verify%20v2.Type.RequestStatusCallbackWorkflow.md)[]

An array of workflow details for the verification request.

## Source

[verify2/lib/types/requestStatusCallback.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify2/lib/types/requestStatusCallback.ts#L8)
