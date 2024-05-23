[**Vonage Verify**](Vonage%20Verify/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Verify](Vonage%20Verify/README.md) / PSD2Parameters

# Type alias: PSD2Parameters

> **PSD2Parameters**: `Omit`\<[`VerificationParameters`](Vonage%20Verify.Interface.VerificationParameters.md), `"brand"` \| `"senderId"` \| `"pinCode"`\> & `object`

Represents parameters for a PSD2 (Payment Services Directive 2)
verification request.

## Type declaration

### amount

> **amount**: `number`

The decimal amount of the payment to be confirmed, in Euros.

### payee

> **payee**: `string`

The payee's name or identifier for the payment confirmation.

## Source

[verify/lib/types/PSD2Parameters.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/types/PSD2Parameters.ts#L7)
