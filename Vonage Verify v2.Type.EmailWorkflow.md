[**Vonage Verify v2**](Vonage%20Verify%20v2/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Verify v2](Vonage%20Verify%20v2/README.md) / EmailWorkflow

# Type alias: EmailWorkflow

> **EmailWorkflow**: `object`

Represents a workflow for sending a verification code via email.

## Type declaration

### channel

> **channel**: [`EMAIL`](Vonage%20Verify%20v2.Enumeration.Channels.md#email)

The communication channel for sending the verification code.

### from?

> `optional` **from**: `string`

(Optional) The sender's email address for the verification email.

### to

> **to**: `string`

The recipient's email address where the verification code will be sent.

## Source

[verify2/lib/types/emailWorkflow.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify2/lib/types/emailWorkflow.ts#L6)
