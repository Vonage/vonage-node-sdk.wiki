[**Vonage Proactive connect**](Vonage%20Proactive%20connect/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Proactive connect](Vonage%20Proactive%20connect/README.md) / ImportFileResponse

# Type alias: ImportFileResponse

> **ImportFileResponse**: `object`

Represents the response when importing data from a file.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

## Type declaration

### deleted?

> `optional` **deleted**: `number`

The number of items deleted during the import process.

### inserted?

> `optional` **inserted**: `number`

The number of items successfully inserted during the import process.

### updated?

> `optional` **updated**: `number`

The number of items updated during the import process.

## Source

[proactive-connect/lib/types/responses/importFileResponse.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/proactive-connect/lib/types/responses/importFileResponse.ts#L7)
