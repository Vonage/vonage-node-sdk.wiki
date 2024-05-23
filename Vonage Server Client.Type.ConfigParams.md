[**Vonage Server Client**](Vonage%20Server%20Client/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Server Client](Vonage%20Server%20Client/README.md) / ConfigParams

# Type alias: ConfigParams

> **ConfigParams**: `object`

Type defining configuration parameters for API requests.

## See

[https://github.com/vonage/vetch](https://github.com/vonage/vetch) for more information on ResponseTypes.

## Type declaration

### apiHost?

> `optional` **apiHost**: `string`

The host for general API requests.

### appendUserAgent?

> `optional` **appendUserAgent**: `string`

A string to append to the User-Agent header in API requests.

### meetingsHost?

> `optional` **meetingsHost**: `string`

The host for meetings-related API requests.

### proactiveHost?

> `optional` **proactiveHost**: `string`

The host for proactive API requests.

### ~~responseType?~~

> `optional` **responseType**: [`ResponseTypes`](Vonage%20Vetch.Enumeration.ResponseTypes.md)

The desired response type for API requests.

#### Deprecated

The client will now use the `content-type` header to decode the
response properly

### restHost?

> `optional` **restHost**: `string`

The host for REST API requests.

### timeout?

> `optional` **timeout**: `number`

The maximum time, in milliseconds, to wait for API responses.

### videoHost?

> `optional` **videoHost**: `string`

The host for video-related API requests.

## Source

[packages/server-client/lib/types/ConfigParams.ts:8](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/server-client/lib/types/ConfigParams.ts#L8)
