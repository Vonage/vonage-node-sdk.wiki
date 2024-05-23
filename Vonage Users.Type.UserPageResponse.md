[**Vonage Users**](Vonage%20Users/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Users](Vonage%20Users/README.md) / UserPageResponse

# Type alias: UserPageResponse

> **UserPageResponse**: `object` & [`APILinks`](Vonage%20Server%20Client.Type.APILinks.md)

Represents a page response containing a list of users.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

## Type declaration

### \_embedded

> **\_embedded**: `object`

An object containing an array of user responses.

### \_embedded.users

> **users**: [`UserResponse`](Vonage%20Users.Type.UserResponse.md)[]

### page\_size

> **page\_size**: `number`

The number of records returned in this response.

## Source

[users/lib/types/responses/userPageResponse.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/users/lib/types/responses/userPageResponse.ts#L11)
