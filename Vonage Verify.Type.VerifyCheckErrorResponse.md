[**Vonage Verify**](Vonage%20Verify/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Verify](Vonage%20Verify/README.md) / VerifyCheckErrorResponse

# Type alias: VerifyCheckErrorResponse

> **VerifyCheckErrorResponse**: `object`

Represents the response object for a failed verification check.

## Type declaration

### error\_text

> **error\_text**: `string`

The error message associated with the failed verification check.

### request\_id

> **request\_id**: `string`

The unique identifier for the verification request.

### status

> **status**: [`CheckStatus`](Vonage%20Verify.Enumeration.CheckStatus.md)

The status of the verification check.

## Source

[verify/lib/types/Response/VerifyCheckErrorResponse.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/types/Response/VerifyCheckErrorResponse.ts#L6)
