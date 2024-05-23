[**Vonage Vetch**](Vonage%20Vetch/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Vetch](Vonage%20Vetch/README.md) / VetchOptions

# Type alias: VetchOptions

> **VetchOptions**: `object`

Options to configure the Vetch request.

## Type declaration

### appendUserAgent?

> `optional` **appendUserAgent**: `string`

Additional user agent string to append.

### ~~body?~~

> `optional` **body**: `Record`\<`string`, `string` \| readonly `string`[]\> \| `string`

#### Deprecated

Use 'data' instead of 'body'

### checkStatus()?

> `optional` **checkStatus**: (`status`) => `boolean`

A function to check the response status.

#### Parameters

• **status**: `number`

#### Returns

`boolean`

### data?

> `optional` **data**: `Record`\<`string`, `string` \| readonly `string`[]\> \| `string`

Request body data. Use 'data' instead of 'body' for newer implementations.

### headers?

> `optional` **headers**: [`Headers`](Vonage%20Vetch.Type.Headers.md)

The headers to be sent with the request.

### method

> **method**: [`HTTPMethods`](Vonage%20Vetch.Enumeration.HTTPMethods.md)

The HTTP method to use for the request, e.g., GET, POST, etc.

### params?

> `optional` **params**: `Record`\<`string`, `string` \| readonly `string`[]\>

Query parameters for the request.

### ~~responseType?~~

> `optional` **responseType**: [`ResponseTypes`](Vonage%20Vetch.Enumeration.ResponseTypes.md)

Expected response type.

#### Deprecated

`ResponseTypes` is deprecated and will be removed in future versions.

### timeout?

> `optional` **timeout**: `number`

Time in milliseconds to wait for the request to complete.

### type

> **type**: [`ContentType`](Vonage%20Vetch.Enumeration.ContentType.md)

The content type for the request, e.g., JSON, WebForm, etc.

### url

> **url**: `string`

The URL endpoint for the request.

## Source

[packages/vetch/lib/types/vetchOptions.ts:7](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/vetch/lib/types/vetchOptions.ts#L7)
