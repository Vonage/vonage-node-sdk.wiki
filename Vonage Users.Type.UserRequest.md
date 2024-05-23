[**Vonage Users**](Vonage%20Users/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Users](Vonage%20Users/README.md) / UserRequest

# Type alias: UserRequest

> **UserRequest**: `object` & `Omit`\<[`UserType`](Vonage%20Users.Type.UserType.md), `"imageUrl"` \| `"properties"`\>

Represents a request to create or update a user.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

## Type declaration

### channels

> **channels**: [`UserChannelsRequest`](Vonage%20Users.Type.UserChannelsRequest.md)

Channels for communication, specifically WebSocket channels.

### image\_url

> **image\_url**: `string`

The URL of the user's image.

### properties

> **properties**: [`UserPropertiesRequest`](Vonage%20Users.Type.UserPropertiesRequest.md)

User properties including custom data.

## Source

[users/lib/types/requests/userRequest.ts:41](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/users/lib/types/requests/userRequest.ts#L41)
