[**Vonage Verify**](Vonage%20Verify/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Verify](Vonage%20Verify/README.md) / VerifyRequestErrorResponse

# Type alias: VerifyRequestErrorResponse

> **VerifyRequestErrorResponse**: `object`

Represents an error response for a Verify request operation.

## Type declaration

### error\_text

> **error\_text**: `string`

The error text providing more information about the error.

### network?

> `optional` **network**: `string`

(Optional) The network associated with the error.

### request\_id?

> `optional` **request\_id**: `string`

(Optional) The unique identifier for the Verify request.

### status

> **status**: `string`

The status code indicating the outcome of the operation.

## Source

[verify/lib/types/Response/VerifyRequestError.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/verify/lib/types/Response/VerifyRequestError.ts#L4)
