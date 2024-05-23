[**Vonage Users**](Vonage%20Users/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Users](Vonage%20Users/README.md) / WebSocketChannelRequest

# Type alias: WebSocketChannelRequest

> **WebSocketChannelRequest**: `object` & `Omit`\<[`WebsocketChannel`](Vonage%20Users.Type.WebsocketChannel.md), `"contentType"`\>

Represents a request to create or update a WebSocket channel.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

## Type declaration

### content-type

> **content-type**: `string`

The content type associated with the WebSocket channel.

## Source

[users/lib/types/requests/websocketChannelRequest.ts:10](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/users/lib/types/requests/websocketChannelRequest.ts#L10)
