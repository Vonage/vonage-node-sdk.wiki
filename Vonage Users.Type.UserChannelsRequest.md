[**Vonage Users**](Vonage%20Users/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Users](Vonage%20Users/README.md) / UserChannelsRequest

# Type alias: UserChannelsRequest

> **UserChannelsRequest**: `object` & `Omit`\<`Pick`\<[`UserType`](Vonage%20Users.Type.UserType.md), `"channels"`\>, `"websocket"`\>

Represents a request to create or update a user's channels.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

## Type declaration

### websocket

> **websocket**: [`WebSocketChannelRequest`](Vonage%20Users.Type.WebSocketChannelRequest.md)[]

An array of WebSocket channel requests.

## Source

[users/lib/types/requests/userRequest.ts:27](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/users/lib/types/requests/userRequest.ts#L27)
