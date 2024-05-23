[**Vonage Users**](Vonage%20Users/README.md) • **Docs**

***

[Documentation](packages.md) / [Vonage Users](Vonage%20Users/README.md) / UserPropertiesRequest

# Type alias: UserPropertiesRequest

> **UserPropertiesRequest**: `object`

Represents a request to create or update a user's properties.

## Remarks

Vonage API's will return information using `snake_case`. This represents the
pure response before the client will transform the keys into `camelCase`.

## Type declaration

### custom\_data

> **custom\_data**: `Record`\<`string`, `string`\>

Custom key-value pairs associated with the user.

#### Remarks

Data here will not have their properties transformed

## Source

[users/lib/types/requests/userRequest.ts:11](https://github.com/Vonage/vonage-node-sdk/blob/51845ea38baf914ab4dc2b82456ea3288352b33a/packages/users/lib/types/requests/userRequest.ts#L11)
