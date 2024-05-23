[**Vonage Verify**](Vonage%20Verify/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Verify](Vonage%20Verify/README.md) / Verification

# Class: Verification

Represents parameters for a verification request.

## Implements

- [`VerificationParameters`](Vonage%20Verify.Interface.VerificationParameters.md)

## Constructors

### new Verification()

> **new Verification**(`phoneNumber`, `brand`, `country`?, `senderId`?, `codeLength`?, `language`?, `lg`?, `pinExpiry`?, `nextEventWait`?, `workflowId`?): [`Verification`](Vonage%20Verify.Class.Verification.md)

#### Parameters

• **phoneNumber**: `string`

• **brand**: `string`

• **country?**: `string`

• **senderId?**: `string`

• **codeLength?**: `number`

• **language?**: [`VerifyLanguages`](Vonage%20Verify.Enumeration.VerifyLanguages.md)

• **lg?**: [`VerifyLanguages`](Vonage%20Verify.Enumeration.VerifyLanguages.md)

• **pinExpiry?**: `number`

• **nextEventWait?**: `number`

• **workflowId?**: [`VerifyWorkflows`](Vonage%20Verify.Enumeration.VerifyWorkflows.md)

#### Returns

[`Verification`](Vonage%20Verify.Class.Verification.md)

#### Source

[verify/lib/classes/Verification.ts:59](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/classes/Verification.ts#L59)

## Properties

### brand

> **brand**: `string`

The brand or application name associated with the verification request.

#### Implementation of

[`VerificationParameters`](Vonage%20Verify.Interface.VerificationParameters.md).[`brand`](Vonage%20Verify.Interface.VerificationParameters.md#brand)

#### Source

[verify/lib/classes/Verification.ts:16](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/classes/Verification.ts#L16)

***

### codeLength?

> `optional` **codeLength**: `number`

The desired length of the verification code (optional).

#### Implementation of

[`VerificationParameters`](Vonage%20Verify.Interface.VerificationParameters.md).[`codeLength`](Vonage%20Verify.Interface.VerificationParameters.md#codelength)

#### Source

[verify/lib/classes/Verification.ts:32](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/classes/Verification.ts#L32)

***

### country?

> `optional` **country**: `string`

The country code associated with the phone number (optional).

#### Implementation of

[`VerificationParameters`](Vonage%20Verify.Interface.VerificationParameters.md).[`country`](Vonage%20Verify.Interface.VerificationParameters.md#country)

#### Source

[verify/lib/classes/Verification.ts:21](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/classes/Verification.ts#L21)

***

### ~~language?~~

> `optional` **language**: `string`

#### Deprecated

This property is deprecated. Use `lg` instead.

#### Source

[verify/lib/classes/Verification.ts:37](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/classes/Verification.ts#L37)

***

### lg?

> `optional` **lg**: [`VerifyLanguages`](Vonage%20Verify.Enumeration.VerifyLanguages.md)

The language for sending verification messages (optional).

#### Implementation of

[`VerificationParameters`](Vonage%20Verify.Interface.VerificationParameters.md).[`lg`](Vonage%20Verify.Interface.VerificationParameters.md#lg)

#### Source

[verify/lib/classes/Verification.ts:42](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/classes/Verification.ts#L42)

***

### nextEventWait?

> `optional` **nextEventWait**: `number`

The duration in seconds to wait before sending the next verification event.

#### Implementation of

[`VerificationParameters`](Vonage%20Verify.Interface.VerificationParameters.md).[`nextEventWait`](Vonage%20Verify.Interface.VerificationParameters.md#nexteventwait)

#### Source

[verify/lib/classes/Verification.ts:52](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/classes/Verification.ts#L52)

***

### number

> **number**: `string`

The phone number to be verified.

#### Implementation of

[`VerificationParameters`](Vonage%20Verify.Interface.VerificationParameters.md).[`number`](Vonage%20Verify.Interface.VerificationParameters.md#number)

#### Source

[verify/lib/classes/Verification.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/classes/Verification.ts#L11)

***

### pinExpiry?

> `optional` **pinExpiry**: `number`

The duration in seconds for which the verification code will be valid.

#### Implementation of

[`VerificationParameters`](Vonage%20Verify.Interface.VerificationParameters.md).[`pinExpiry`](Vonage%20Verify.Interface.VerificationParameters.md#pinexpiry)

#### Source

[verify/lib/classes/Verification.ts:47](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/classes/Verification.ts#L47)

***

### senderId?

> `optional` **senderId**: `string`

The sender ID or phone number that will be used to send verification
messages (optional).

#### Implementation of

[`VerificationParameters`](Vonage%20Verify.Interface.VerificationParameters.md).[`senderId`](Vonage%20Verify.Interface.VerificationParameters.md#senderid)

#### Source

[verify/lib/classes/Verification.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/classes/Verification.ts#L27)

***

### workflowId?

> `optional` **workflowId**: [`VerifyWorkflows`](Vonage%20Verify.Enumeration.VerifyWorkflows.md)

The workflow ID for customizing the verification process (optional).

#### Implementation of

[`VerificationParameters`](Vonage%20Verify.Interface.VerificationParameters.md).[`workflowId`](Vonage%20Verify.Interface.VerificationParameters.md#workflowid)

#### Source

[verify/lib/classes/Verification.ts:57](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/classes/Verification.ts#L57)
