[**Vonage Users**](Vonage%20Users/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Users](Vonage%20Users/README.md) / WebSocketChannelResponse

# Type alias: WebSocketChannelResponse

> **WebSocketChannelResponse**: `object` & `Omit`\<[`WebsocketChannel`](Vonage%20Users.Type.WebsocketChannel.md), `"contentType"`\>

Represents a response containing WebSocket channel information.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

## Type declaration

### content-type

> **content-type**: `string`

The content type associated with the WebSocket channel.

## Source

[users/lib/types/responses/websocketChannelResponse.ts:9](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/users/lib/types/responses/websocketChannelResponse.ts#L9)
