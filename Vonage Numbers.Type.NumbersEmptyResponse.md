[**Vonage Numbers**](Vonage%20Numbers/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Numbers](Vonage%20Numbers/README.md) / NumbersEmptyResponse

# Type alias: NumbersEmptyResponse

> **NumbersEmptyResponse**: `object`

Represents a response with optional error code and label for empty number-related operations.

## Type declaration

### error-code?

> `optional` **error-code**: `200` \| `401` \| `number`

The error code, if an error occurred during the operation.
Example: "E001".

### error-code-label?

> `optional` **error-code-label**: `string`

A human-readable label or description of the error code.
Example: "Invalid request."

### errorCode?

> `optional` **errorCode**: `string`

The error code, if an error occurred during the operation.
Example: "E001".

### errorCodeLabel?

> `optional` **errorCodeLabel**: `string`

A human-readable label or description of the error code.
Example: "Invalid request."

## Source

[numbers/lib/types/NumbersEmptyResponse.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/numbers/lib/types/NumbersEmptyResponse.ts#L4)
