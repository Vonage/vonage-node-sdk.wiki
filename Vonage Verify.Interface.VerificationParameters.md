[**Vonage Verify**](Vonage%20Verify/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Verify](Vonage%20Verify/README.md) / VerificationParameters

# Interface: VerificationParameters

Represents parameters for a verification request.

## Properties

### brand

> **brand**: `string`

An 18-character alphanumeric string you can use to personalize the
verification request SMS body, to help users identify your company or
application name. For example: "Your Acme Inc PIN is ..."

#### Source

[verify/lib/types/VerificationParams.ts:18](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/types/VerificationParams.ts#L18)

***

### codeLength?

> `optional` **codeLength**: `number`

(Optional) The length of the verification code.

#### Source

[verify/lib/types/VerificationParams.ts:38](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/types/VerificationParams.ts#L38)

***

### country?

> `optional` **country**: `string`

(Optional) The two-character country code if the number is not provided in
international format or if you are not sure if the number is correctly
formatted. Verify will then format the number for you.

#### Source

[verify/lib/types/VerificationParams.ts:25](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/types/VerificationParams.ts#L25)

***

### lg?

> `optional` **lg**: [`VerifyLanguages`](Vonage%20Verify.Enumeration.VerifyLanguages.md)

(Optional) The language used for the Verify request.

#### Source

[verify/lib/types/VerificationParams.ts:43](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/types/VerificationParams.ts#L43)

***

### nextEventWait?

> `optional` **nextEventWait**: `number`

(Optional) The wait time in seconds between attempts to deliver the
verification code.

#### Source

[verify/lib/types/VerificationParams.ts:55](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/types/VerificationParams.ts#L55)

***

### number

> **number**: `string`

The mobile or landline phone number to verify. Unless you are setting
country explicitly, this number must be in E.164 format.

#### Source

[verify/lib/types/VerificationParams.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/types/VerificationParams.ts#L11)

***

### pinCode?

> `optional` **pinCode**: `string`

(Optional) A custom PIN to send to the user. If a PIN is not provided,
Verify will generate a random PIN for you. This feature is not enabled by
default - please discuss with your Account Manager if you would like it
enabled. If this feature is not enabled on your account, error status 20
will be returned.

#### Source

[verify/lib/types/VerificationParams.ts:70](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/types/VerificationParams.ts#L70)

***

### pinExpiry?

> `optional` **pinExpiry**: `number`

(Optional) How long the generated verification code is valid for,
in seconds.

#### Source

[verify/lib/types/VerificationParams.ts:49](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/types/VerificationParams.ts#L49)

***

### senderId?

> `optional` **senderId**: `string`

(Optional) An 11-character alphanumeric string that represents the identity
of the sender of the verification request. Depending on the destination of
the phone number you are sending the verification SMS to, restrictions
might apply.

#### Source

[verify/lib/types/VerificationParams.ts:33](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/types/VerificationParams.ts#L33)

***

### workflowId?

> `optional` **workflowId**: [`VerifyWorkflows`](Vonage%20Verify.Enumeration.VerifyWorkflows.md)

(Optional) Selects the predefined sequence of SMS and TTS (Text To Speech)
actions to use in order to convey the PIN to your user.

#### Source

[verify/lib/types/VerificationParams.ts:61](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/types/VerificationParams.ts#L61)
