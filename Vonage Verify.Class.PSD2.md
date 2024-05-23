[**Vonage Verify**](Vonage%20Verify/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Verify](Vonage%20Verify/README.md) / PSD2

# Class: PSD2

Represents parameters for a PSD2 (Payment Services Directive 2) verification
request.

## Implements

- [`PSD2Parameters`](Vonage%20Verify.Type.PSD2Parameters.md)

## Constructors

### new PSD2()

> **new PSD2**(`phoneNumber`, `payee`, `amount`, `country`?, `codeLength`?, `language`?, `lg`?, `pinExpiry`?, `nextEventWait`?, `workflowId`?): [`PSD2`](Vonage%20Verify.Class.PSD2.md)

#### Parameters

• **phoneNumber**: `string`

• **payee**: `string`

• **amount**: `number`

• **country?**: `string`

• **codeLength?**: `number`

• **language?**: [`VerifyLanguages`](Vonage%20Verify.Enumeration.VerifyLanguages.md)

• **lg?**: [`VerifyLanguages`](Vonage%20Verify.Enumeration.VerifyLanguages.md)

• **pinExpiry?**: `number`

• **nextEventWait?**: `number`

• **workflowId?**: [`VerifyWorkflows`](Vonage%20Verify.Enumeration.VerifyWorkflows.md)

#### Returns

[`PSD2`](Vonage%20Verify.Class.PSD2.md)

#### Source

[verify/lib/classes/PSD2.ts:59](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/classes/PSD2.ts#L59)

## Properties

### amount

> **amount**: `number`

The decimal amount of the payment to be confirmed, in Euros.

#### Implementation of

`PSD2Parameters.amount`

#### Source

[verify/lib/classes/PSD2.ts:22](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/classes/PSD2.ts#L22)

***

### codeLength?

> `optional` **codeLength**: `number`

The desired length of the verification code (optional).

#### Implementation of

`PSD2Parameters.codeLength`

#### Source

[verify/lib/classes/PSD2.ts:32](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/classes/PSD2.ts#L32)

***

### country?

> `optional` **country**: `string`

The country code associated with the phone number (optional).

#### Implementation of

`PSD2Parameters.country`

#### Source

[verify/lib/classes/PSD2.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/classes/PSD2.ts#L27)

***

### ~~language?~~

> `optional` **language**: `string`

#### Deprecated

This property is deprecated. Use `lg` instead.

#### Source

[verify/lib/classes/PSD2.ts:37](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/classes/PSD2.ts#L37)

***

### lg?

> `optional` **lg**: [`VerifyLanguages`](Vonage%20Verify.Enumeration.VerifyLanguages.md)

The language for sending verification messages (optional).

#### Implementation of

`PSD2Parameters.lg`

#### Source

[verify/lib/classes/PSD2.ts:42](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/classes/PSD2.ts#L42)

***

### nextEventWait?

> `optional` **nextEventWait**: `number`

The duration in seconds to wait before sending the next verification event.

#### Implementation of

`PSD2Parameters.nextEventWait`

#### Source

[verify/lib/classes/PSD2.ts:52](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/classes/PSD2.ts#L52)

***

### number

> **number**: `string`

The phone number to be verified.

#### Implementation of

`PSD2Parameters.number`

#### Source

[verify/lib/classes/PSD2.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/classes/PSD2.ts#L12)

***

### payee

> **payee**: `string`

The payee's name or identifier for the payment confirmation.

#### Implementation of

`PSD2Parameters.payee`

#### Source

[verify/lib/classes/PSD2.ts:17](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/classes/PSD2.ts#L17)

***

### pinExpiry?

> `optional` **pinExpiry**: `number`

The duration in seconds for which the verification code will be valid.

#### Implementation of

`PSD2Parameters.pinExpiry`

#### Source

[verify/lib/classes/PSD2.ts:47](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/classes/PSD2.ts#L47)

***

### workflowId?

> `optional` **workflowId**: [`VerifyWorkflows`](Vonage%20Verify.Enumeration.VerifyWorkflows.md)

The workflow ID for customizing the verification process (optional).

#### Implementation of

`PSD2Parameters.workflowId`

#### Source

[verify/lib/classes/PSD2.ts:57](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/classes/PSD2.ts#L57)
