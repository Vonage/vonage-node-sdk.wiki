[**Vonage Voice**](Vonage%20Voice/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Voice](Vonage%20Voice/README.md) / WebsocketEndpoint

# Type alias: WebsocketEndpoint

> **WebsocketEndpoint**: `object`

Represents a WebSocket endpoint, which can be used as a call destination.

## Type declaration

### contentType?

> `optional` **contentType**: `string`

An optional content type to specify the format of the data sent to the WebSocket endpoint.

### headers?

> `optional` **headers**: `Record`\<`string`, `unknown`\>

Optional headers to include when connecting to the WebSocket endpoint.

### type

> **type**: `"websocket"`

Specifies the type of endpoint, which is 'websocket' for WebSocket.

### uri

> **uri**: `string`

The URI (Uniform Resource Identifier) of the WebSocket endpoint.

## Source

[voice/lib/types/Endpoint/WebsocketEndpoint.ts:4](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/voice/lib/types/Endpoint/WebsocketEndpoint.ts#L4)
