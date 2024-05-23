[**Vonage Vetch**](Vonage%20Vetch/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Vetch](Vonage%20Vetch/README.md) / VetchPromise

# Type alias: ~~VetchPromise\<T\>~~

> **VetchPromise**\<`T`\>: `Promise`\<[`VetchResponse`](Vonage%20Vetch.Type.VetchResponse.md)\<`T`\>\>

Type representing a promise that resolves with a standardized Vetch API
response. Vetch ("Vonage Fetch") ensures a consistent API response
structure, irrespective of the HTTP adapter utilized by the developer.

## Deprecated

## Type parameters

• **T**

The type of the data payload in the VetchResponse, expected to be an object that has been decoded from JSON or WebForm.

## Source

[packages/vetch/lib/types/vetchPromise.ts:12](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/vetch/lib/types/vetchPromise.ts#L12)
