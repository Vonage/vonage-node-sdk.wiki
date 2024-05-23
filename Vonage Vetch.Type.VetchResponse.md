[**Vonage Vetch**](Vonage%20Vetch/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Vetch](Vonage%20Vetch/README.md) / VetchResponse

# Type alias: VetchResponse\<T\>

> **VetchResponse**\<`T`\>: `object`

Represents the response returned by a Vetch request.

## Type parameters

• **T**

The type of the response data.

## Type declaration

### config

> **config**: [`VetchOptions`](Vonage%20Vetch.Type.VetchOptions.md)

The configuration options used for the request.

### data

> **data**: `T`

The parsed response data.

### headers

> **headers**: [`Headers`](Vonage%20Vetch.Type.Headers.md)

The response headers.

### request

> **request**: [`VetchOptions`](Vonage%20Vetch.Type.VetchOptions.md)

The configuration options for the request (same as 'config').

### status

> **status**: `number`

The HTTP status code of the response.

### statusText

> **statusText**: `string`

The HTTP status text of the response.

## Source

[packages/vetch/lib/types/vetchResponse.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/vetch/lib/types/vetchResponse.ts#L9)
