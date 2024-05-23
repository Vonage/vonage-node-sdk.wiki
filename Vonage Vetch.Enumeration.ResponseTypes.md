[**Vonage Vetch**](Vonage%20Vetch/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Vetch](Vonage%20Vetch/README.md) / ResponseTypes

# Enumeration: ~~ResponseTypes~~

## Deprecated

Enum representing the expected response types for API requests. This was
originaly used to set what the expected response type will be. It is better
to use the content-type header from the response to decode properly.

## Enumeration Members

### ~~json~~

> **json**: `"json"`

Represents a JSON-formatted response.

#### Source

[packages/vetch/lib/enums/responseTypes.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/vetch/lib/enums/responseTypes.ts#L11)

***

### ~~stream~~

> **stream**: `"stream"`

Represents a stream response, typically for handling large data or files.

#### Source

[packages/vetch/lib/enums/responseTypes.ts:16](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/vetch/lib/enums/responseTypes.ts#L16)

***

### ~~text~~

> **text**: `"text"`

Represents a plain text response.

#### Source

[packages/vetch/lib/enums/responseTypes.ts:21](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/vetch/lib/enums/responseTypes.ts#L21)
