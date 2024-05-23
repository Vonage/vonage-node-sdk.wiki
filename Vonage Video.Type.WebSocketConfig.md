[**Vonage Video**](Vonage%20Video/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Video](Vonage%20Video/README.md) / WebSocketConfig

# Type alias: WebSocketConfig

> **WebSocketConfig**: `object`

Configuration options for establishing a WebSocket connection.

## Type declaration

### audioRate?

> `optional` **audioRate**: [`AudioRate`](Vonage%20Video.Enumeration.AudioRate.md)

The audio rate to be used for the WebSocket connection.

### headers?

> `optional` **headers**: `object`

Optional headers to include in the WebSocket request.

#### Index signature

 \[`key`: `string`\]: `string`

### streams?

> `optional` **streams**: `string`[]

An array of stream IDs to associate with the WebSocket connection.

### uri

> **uri**: `string`

The URI to connect to the WebSocket server.

## Source

[video/lib/types/WebSocketConfig.ts:6](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/video/lib/types/WebSocketConfig.ts#L6)
