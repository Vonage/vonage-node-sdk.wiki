[**Vonage Verify v2**](Vonage%20Verify%20v2/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Verify v2](Vonage%20Verify%20v2/README.md) / SMSWorkflow

# Type alias: SMSWorkflow

> **SMSWorkflow**: `object`

Represents a workflow for sending a verification code via SMS.

## Type declaration

### appHash?

> `optional` **appHash**: `string`

(Optional) An application-specific hash value for the SMS workflow.

### channel

> **channel**: [`SMS`](Vonage%20Verify%20v2.Enumeration.Channels.md#sms)

The communication channel for sending the verification code.

### contentId?

> `optional` **contentId**: `string`

Optional value corresponding to a TemplateID for SMS delivery using Indian Carriers

### entityId?

> `optional` **entityId**: `string`

Optional PEID required for SMS delivery using Indian Carriers

### from?

> `optional` **from**: `string`

An optional sender number, in the E.164 format.
Don't use a leading + or 00 when entering a phone number, start with the
country code, for example, 447700900000.

#### Remarks

If no from number is given, the request will default to the brand.

### to

> **to**: `string`

The recipient's phone number where the verification code will be sent,
in the E.164 format.

## Source

[verify2/lib/types/smsWorkflow.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify2/lib/types/smsWorkflow.ts#L6)
